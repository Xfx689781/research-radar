# Research digest · 2026-12-10
<!-- {% raw %} -->

New papers posted from about 2026-12-09 to 2026-12-10 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[GRNBench: from raw counts to held-out evaluation of gene regulatory network inference in single-cell RNA-seq](https://www.biorxiv.org/content/10.64898/2026.12.07.771939v1)** (Computational and systems biology): Researchers try to work out which genes control which other genes by reading activity levels from individual cells. This paper presents a standard, open test setup for comparing the many software tools that do this, covering how the raw data is cleaned, what reference answers are used, and how results are scored. Across 159 public datasets, the authors report that agreement with the reference varied widely from dataset to dataset, and that simpler methods and a fixed cleaning routine did about as well as or better than more complicated choices.
- **[Maximal cliques in random graphs and hypergraphs: asymptotic enumeration, oscillations, localisation, and concentration](https://arxiv.org/abs/2612.12778)** (Combinatorics): The paper studies random networks: start with n points and connect each group of r points independently with probability p (r = 2 gives ordinary graphs). It counts "maximal cliques," meaning groups that are fully connected and cannot be extended by adding any other point. The authors give a precise estimate of the expected number of these groups, and show how that expectation wobbles as n grows and that typical counts stay close to their average.
- **[The ADHM construction as an equivalence of derived categories](https://arxiv.org/abs/2612.12309)** (Algebraic geometry): This is a pure mathematics paper about two different mathematical settings that describe the same underlying structure: geometric objects (sheaves) on the projective plane, and algebraic objects (modules over a quiver algebra). The authors show that the two settings are equivalent in the derived sense, meaning their associated higher-level structures match, and they build the translation explicitly using a known tilting procedure.

## Probability

### [Reflected Backward Stochastic Differential Equations on Meyer $\sigma$-Fields and Nonlinear Optimal Stopping](https://arxiv.org/abs/2612.12983)
*Badr Elmansouri, Anas Ouknine, Youssef Ouknine* · `math.PR` · arXiv:2612.12983v1 · relevance 0.19

- **In one sentence**: The paper develops reflected backward stochastic differential equations on a Meyer σ-field (an information structure between predictable and optional times), with a Lipschitz driver and an arbitrary Λ-measurable obstacle, and identifies the solution as a nonlinear optimal stopping value attained by El Karoui's divided stopping times.
- **In plain words**: The paper studies a mathematical model of making a decision over time when a random process can jump unexpectedly. It distinguishes events that can be acted on the instant they happen from events that can only be acted on just afterwards, and it sets up the tools for finding the best time to stop under a non-standard way of valuing outcomes. The authors show that the problem has a unique solution, that this solution equals the best achievable value, and that the best value can be reached by a particular kind of split stopping rule. The known results for the two extreme cases are recovered as special instances.
- **Why it matters**: Optimal stopping and reflected equations underpin pricing of American-style options and other decisions under uncertainty, so extending the theory to jumps and to a wider class of information structures may matter to that area. The text does not indicate specific applications, so the practical reach is unclear from the abstract alone.
- **Background needed**: - Filtration: a mathematical way of describing information revealed over time.
- Stopping time: a random time whose occurrence is decided by information available up to that time; optimal stopping asks for the best such time to act.
- Predictable vs. optional times: predictable times can be foreseen by a small advance warning; optional times may come as complete surprises. Meyer σ-fields sit between these two.
- Brownian motion and martingales: standard models of continuous random noise and of fair-game random processes; "discontinuous" martingales allow sudden jumps.
- Backward stochastic differential equation (BSDE): an equation solved backward from a fixed final time, whose solution is a random process; "reflected" means it is kept above a given obstacle.
- Nonlinear expectation: a way of valuing random outcomes that is not a simple average, used for risk-sensitive valuation.
- Lipschitz driver: a condition that the equation's nonlinear term changes at a controlled rate, which guarantees well-posedness. · level: research-level

<details><summary>Original abstract</summary>

Meyer $\sigma$-fields $\Lambda$, lying between the predictable and the optional $\sigma$-fields of a filtration, describe information structures in which some surprises can be acted upon at the moment they occur and others only immediately afterwards. We develop the theory of reflected backward stochastic differential equations on such a $\sigma$-field, in a general filtration supporting a Brownian motion and possibly discontinuous martingales, with an arbitrary, possibly completely irregular, $\Lambda$-measurable obstacle and a Lipschitz driver. The building blocks are as follows. We introduce a $\Lambda$-nonlinear expectation, generated by a backward equation of a new type in which the orthogonal martingale is replaced by its $\Lambda$-projection, and prove that it is time consistent along $\Lambda$-stopping times. We derive an Ito--Mertens formula for the resulting ladlag processes. We then prove existence and uniqueness of the $\Lambda$-reflected BSDE, together with a priori estimates. Its solution is the value of a nonlinear optimal stopping problem over $\Lambda$-stopping times, and this value is attained by El Karoui's divided stopping times, for every Lipschitz driver. The predictable and the optional theories are recovered as the two extreme cases.

</details>

### [Cycle Counts in a Geometric Random Graph on the Discrete Circle](https://arxiv.org/abs/2612.12726)
*Xinxu Yao* · `math.PR` · arXiv:2612.12726v1 · relevance 0.18

- **In one sentence**: The paper studies the expected number and Poisson limit of fixed-length cycles in a long-range geometric random graph on the discrete circle Z/NZ, where edge probabilities decay as a power of circular distance with exponent alpha in (0,1).
- **In plain words**: The paper looks at a random network of points placed around a ring, where two points are more likely to be linked the closer they are along the ring, but with a slow fade-off so distant points still connect sometimes. It counts how many closed loops of a fixed length appear in such a network. The reported finding is that this count behaves in three different ways depending on how loop length compares with the fade-off rate: it levels off at a constant, grows like a logarithm, or grows like a power of the network size.
- **Why it matters**: The count of short loops measures how far a random network is from being tree-like, which matters in areas such as statistical physics and network modeling. The text does not say how these results connect to specific applications, so any wider relevance is uncertain.
- **Background needed**: - Random graph: a network where each possible link between two nodes is included independently with some probability.
- Discrete circle Z/NZ: N points arranged in a ring; graph distance is the shortest number of steps around the ring.
- Cycle of length k: a closed loop passing through k distinct nodes.
- Power-law decay: the link probability falls off as a fixed power of distance, here with exponent alpha between 0 and 1.
- Asymptotic regimes: how the expected count behaves as the network size N grows (constant, logarithmic, or polynomial growth).
- Poisson distribution: the law for counting rare, roughly independent events; the paper shows this holds when alpha is below 2/3. · level: research-level

<details><summary>Original abstract</summary>

This paper studies a geometric random graph model on the discrete circle $\mathbb Z/N\mathbb Z$, in which an edge between distinct vertices $u$ and $v$ is present independently with probability \[p(u,v)=\min \left\{ \frac {c}{N^{1-\alpha} \rho(u,v)^\alpha},1 \right\},\quad 0<\alpha<1, \] where $\rho(u,v)$ is the graph distance. The main focus is on the number of cycles of a fixed length, which provides a natural measure of the deviation from a tree-like structure. The expected number of $k$-cycles is shown to exhibit different asymptotic regimes depending on the relationship between $k$ and the decay parameter $\alpha$. More precisely, it converges to a finite constant when $k(1-\alpha)>1$, grows logarithmically in the critical case $k(1-\alpha)=1$, and grows polynomially when $k(1-\alpha)<1$. In addition, when $\alpha<2/3$, the number of $k$-cycles is asymptotically Poisson distributed.

</details>

## Differential geometry

### [On the Calabi-Choe Problem for minimal surfaces of $\mathbb{S}^3$](https://arxiv.org/abs/2612.11924)
*G. Pacelli Bessa, Leandro F. Pessa* · `math.DG` · arXiv:2612.11924v1 · relevance 0.28

- **In one sentence**: The paper studies the limit set of a stochastically complete minimal surface in a hemisphere of S^3, showing that if the equatorial part of that limit set has 2-dimensional Hausdorff measure below 4π, the surface has finite mean exit time and is therefore stochastically incomplete.
- **In plain words**: The paper looks at a curved, soap-film-like surface living inside a hemisphere of a three-dimensional sphere, and at the set of points where the surface "reaches out" to the boundary. It asks how big the part of that boundary set lying on the equator is. The main finding, as stated in the text, is that if this equatorial part is small enough (less than 4π in a standard size measure), then a random walker on the surface leaves it in finite average time, which means the surface is stochastically incomplete.
- **Why it matters**: This is a partial result on a named open question (the Calabi-Choe problem) about when minimal surfaces are stochastically complete, a question linking geometry to probability on surfaces. The text gives only the stated threshold result; it does not indicate how far the threshold is from sharp or what further consequences follow.
- **Background needed**: - Minimal surface: a surface with zero mean curvature, like a soap film, locally area-minimizing.
- Hemisphere of S^3: half of the three-dimensional unit sphere, a standard curved ambient space.
- Limit set: the points at the edge of the region where the surface accumulates, here near the boundary of the hemisphere.
- Stochastic completeness: a surface is stochastically complete if Brownian motion on it never escapes to infinity in finite time; incomplete means it can escape.
- Mean exit time: the average time a random walker takes to leave the surface; finiteness implies incompleteness.
- Hausdorff measure: a generalized way of measuring the size of irregular sets; 2-dimensional measure generalizes area. · level: research-level

<details><summary>Original abstract</summary>

In this note, we investigate the geometry of the limit set of a stochastically complete minimal surface immersed in a hemisphere of $\mathbb{S}^3$. We show that if the equatorial part of the limit set of the surface has $2$-dimensional Hausdorff measure strictly smaller than $4\pi$, then the surface has finite mean exit time and, consequently, $M$ is stochastically incomplete.

</details>

### [Systolic growth of filiform Lie groups and a sharp bound in fixed dimension](https://arxiv.org/abs/2612.12267)
*Shaoqiang Deng, Junna Ni* · `math.DG` · arXiv:2612.12267v1 · relevance 0.21

- **In one sentence**: The paper computes the systolic growth of simply connected nilpotent Lie groups with filiform Lie algebras (dimension at least 4) that admit lattices, determines the possible excess exponents in fixed dimension, and gives a sharp bound on that excess together with families of rational examples attaining it.
- **In plain words**: The paper studies how the shortest closed loops in a certain family of curved, symmetric spaces grow as the loops are allowed to become larger. For one specific class of these spaces, it works out the exact growth rate, and shows that the extra term in that rate can take only finitely many values in each fixed dimension. It then finds the largest possible extra term and builds infinitely many examples that reach it.
- **Why it matters**: The result pins down the least polynomial exponent that bounds systolic growth across all such groups and their lattices in a given dimension, which sharpens a general upper bound. The text does not indicate applications beyond this geometric question, so its wider significance is uncertain.
- **Background needed**: - Lie group: a continuous group of symmetries that is also a smooth manifold; its Lie algebra is the associated linear-algebra object describing infinitesimal motions.
- Nilpotent and filiform: a nilpotent Lie algebra has a finite chain of brackets that eventually vanishes; filiform is a especially "thin" nilpotent type with a long chain.
- Lattice: a discrete subgroup with compact quotient, which gives a closed manifold to study.
- Systolic growth: how the length of the shortest non-contractible loop (systole) in the space scales as the volume of the space grows, expressed as a power r^exponent.
- Homogeneous dimension: a weighted dimension count that sets the baseline growth exponent.
- Structure constants: numbers defining how basis elements of the Lie algebra bracket together; rational means they are rational numbers. · level: research-level

<details><summary>Original abstract</summary>

We study the systolic growth of simply connected nilpotent Lie groups. Let $G$ be such a group of dimension $n\ge4$ whose Lie algebra is filiform. We prove that, if $G$ admits a lattice, the systolic growth of the group and of each of its lattices is equivalent to $r^{D+h}$, where $D$ is the homogeneous dimension. For fixed $n$, there are only finitely many possible rational values of $h$, and the value is determined by polynomial equalities and inequations in the structure constants. The values in dimension six are $0,\frac{1}{2},1,2$. We then determine the largest possible excess: for $n\ge 5$ it is $\lfloor(n-2)^2/8\rfloor$. Consequently, $1+n(n-1)/2+\lfloor(n-2)^2/8\rfloor$ is the least exponent which gives a polynomial upper bound for the systolic growth of all $n$-dimensional simply connected nilpotent Lie groups admitting lattices, and for the growth of their lattices. Finally, for every $n\ge9$, we construct infinitely many rational filiform Lie algebras attaining this bound. These algebras have the same central quotient and associated graded algebra, but are pairwise nonisomorphic over $\mathbb{C}$.

</details>

## Partial differential equations

### [The Strauss exponent for strongly damped waves: the radial case](https://arxiv.org/abs/2612.12667)
*Wenhui Chen* · `math.AP` · arXiv:2612.12667v1 · relevance 0.16

- **In one sentence**: For the semilinear strongly damped wave equation in radial high dimensions (n ≥ 4), the paper argues that the classical Strauss exponent is the critical exponent, proving global existence above it and blow-up below it when the initial integral is positive.
- **In plain words**: The paper studies a wave-type equation with extra friction-like damping that describes how a disturbance spreads and fades while also being pushed by a nonlinear force. The authors ask at what strength of that nonlinear push the solutions survive forever versus blow up in finite time. For data with radial symmetry in dimensions four and higher, they find the threshold is the same as for the ordinary wave equation.
- **Why it matters**: The text settles a critical-exponent question posed by D'Abbicco and Reissig (2014) for radial data in dimensions n ≥ 4, so it gives a definite answer within that setting. The text does not say how far the radial restriction can be removed, so its wider reach is unclear.
- **Background needed**: - Semilinear wave equation: a wave equation with a nonlinear term |u|^p that can make solutions grow.
- Strauss exponent: a special power p that marks the boundary between long-time survival and blow-up for the ordinary wave equation.
- Strong damping: an extra term involving the time derivative of the Laplacian that damps high-frequency oscillations.
- Critical exponent: the threshold power separating global existence from finite-time blow-up.
- Radial data: initial conditions that depend only on distance from the origin, which simplifies the analysis.
- Blow-up condition: the solution becomes infinitely large in finite time; here it is guaranteed when the integral of the initial data is positive. · level: research-level

<details><summary>Original abstract</summary>

For the semilinear strongly damped wave equation in high dimensions, that is \begin{align*} u_{tt}-\Delta u-\Delta u_t=|u|^p\ \ \mbox{in}\ \ \mathbb{R}^n\ (n\geqslant4), \end{align*} we identify the Strauss exponent $p_{\mathrm{Str}}(n)$ of the classical semilinear wave equation as the critical exponent, at least in the radial framework. For $p>p_{\mathrm{Str}}(n)$, we use a weighted average of the free wave propagator to obtain global in-time Sobolev solutions with pointwise decay for sufficiently small data. For $1<p<p_{\mathrm{Str}}(n)$, we prove finite-time blow-up whenever $\int_{\mathbb R^n}u_1(x)\,\mathrm{d} x>0$. We derive a recursive lower bound for the integral of $|u|^p$ over expanding space-time cylinders by testing with a new positive adjoint weight and estimating the weighted contribution of the solution outside the wave front. This answers the critical exponent question of D'Abbicco and Reissig (2014) for radial data in dimensions $n\geqslant4$.

</details>

### [A space-like Landis theorem for parabolic equations with time-independent potentials](https://arxiv.org/abs/2612.13299)
*Vedansh Arya, Agnid Banerjee* · `math.AP` · arXiv:2612.13299v1 · relevance 0.12

- **In one sentence**: The paper proves a space-like Landis-type uniqueness theorem for ancient solutions of parabolic equations with bounded, time-independent real potentials under a gradient decay assumption, via an elliptic lifting built from time-derivative estimates and a quantitative propagation-of-smallness bound.
- **In plain words**: The paper studies how solutions to a heat-type equation (one that describes things like diffusion or temperature spreading out) behave when they are defined for all past times. Its question is whether such a solution must be zero if it is very small in a suitable sense, which is a uniqueness or "cannot vanish too fast" type of statement. The authors answer this for a specific class of equations whose coefficient does not change over time, under an assumption that the coefficient's gradient decays, and they do so by turning the time-dependent problem into a fixed-time elliptic one.
- **Why it matters**: Landis-type results describe how fast a solution can decay, and sharp versions of them matter for unique continuation questions in PDE theory. The text does not claim wider applications, so its reach beyond this class of equations is unclear from the text alone.
- **Background needed**: - Parabolic equation: a diffusion-type PDE in which solutions evolve over time, like heat spreading through a material.
- Ancient solution: a solution defined for all negative times, i.e. extending infinitely into the past.
- Potential: a coefficient term in the equation; here it is bounded, real-valued, and does not depend on time.
- Landis-type theorem: a result saying a solution cannot decay too quickly to zero unless it is identically zero.
- Space-like: the result concerns decay as one moves in space rather than in time.
- Elliptic lifting: rewriting a time-dependent problem as a time-independent (elliptic) problem in an extra dimension, a technique attributed in the text to F.-H. Lin.
- Gradient decay assumption: a condition that the spatial slope of the potential becomes small far away.
- Propagation of smallness: a quantitative estimate showing that if a solution is small in one region, it stays small in a related region. · level: research-level

<details><summary>Original abstract</summary>

We establish a space-like Landis-type uniqueness result for ancient solutions to parabolic equations with bounded, time-independent, real-valued potentials satisfying a suitable gradient decay assumption. Inspired by the work of F.-H. Lin, we use time derivative estimates to construct a global elliptic lifting of the parabolic solution. The desired result is then obtained by adapting the elliptic argument of Lin and Wang in combination with a quantitative propagation-of-smallness estimate.

</details>

## Harmonic analysis

### [Endpoint sparse bounds for oscillatory singular integrals with rough kernels](https://arxiv.org/abs/2612.12959)
*Yanping Chen, Pengfei Lu* · `math.CA` · arXiv:2612.12959v1 · relevance 0.21

- **In one sentence**: The paper proves a (1,p) sparse domination bound, with constant growing at most linearly in p', for the maximal truncated rough oscillatory singular integral with phase P(x,y) and kernel Omega, including the endpoint p = q' when Omega lies in L^{q,1} log L.
- **In plain words**: The paper studies a averaging-type operator that takes a function, weights it by a rapidly oscillating factor and a rough, direction-dependent kernel, and then takes the largest value over all truncation scales. The authors show this operator can be controlled by a simpler "sparse" family of local averages, which makes its size easier to bound in many function spaces. The result is stated for a range of exponents and reaches the boundary case under an extra integrability condition on the kernel.
- **Why it matters**: Sparse bounds are a standard tool for getting norm estimates on singular integrals, so a sharper version, including the endpoint, is useful to specialists in this area. The text does not say what applications beyond these estimates it might have, so any wider connection is uncertain.
- **Background needed**: - Singular integral: an averaging operator whose kernel blows up near the origin, requiring a truncation at scale epsilon.
- Maximal truncation operator: takes the supremum over all truncation scales epsilon.
- Oscillatory factor e^{iP(x,y)}: a complex phase from a real polynomial that makes cancellation stronger.
- Rough kernel Omega: only assumed integrable on the unit sphere with mean zero, not smooth.
- Sparse bound: domination of the operator by a sum of averages over a sparse family of cubes.
- Exponents p, q and conjugate p' (1/p + 1/p' = 1); L^{q,1} log L is a refined integrability (Lorentz and log-Orlicz) class.
- Endpoint: the boundary exponent p = q' where estimates often fail without extra conditions. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study the maximal truncation operator of rough oscillatory singular integrals $$T_{P,\Omega}^* f(x) = \sup_{\varepsilon > 0} \left| \int_{|x-y| > \varepsilon} e^{iP(x,y)} \frac{\Omega(x-y)}{|x-y|^n} f(y) dy \right|,$$ where $P(x,y)$ is a real-valued polynomial, and $\Omega$ satisfies $\int_{\mathbb S^{n-1}}\Omega d\sigma=0$ and $\Omega(r\theta)=\Omega(\theta)$ for all $r>0$, $\theta\in\mathbb S^{n-1}$. We establish a $(1,p)$ sparse bound for $T_{P,\Omega}^*$, with the sparse constant growing at most linearly in $p'$. When $\Omega \in L^{q,1} \log L$, the estimate includes the endpoint $p=q'$.

</details>

### [Nonconvex Chebyshev sets in real Hilbert spaces](https://arxiv.org/abs/2612.13653)
*Ilia Bardamov, Yury Skvortsov* · `math.FA` · arXiv:2612.13653v1 · relevance 0.20

- **In one sentence**: The paper constructs nonconvex Chebyshev sets (sets where every point has exactly one nearest point) in the standard nonseparable and separable real Hilbert spaces, each with a bounded open convex complement, and deduces that every infinite-dimensional real Hilbert space contains one.
- **In plain words**: The paper asks whether a shape that is "unique-nearest-point" must also be convex, meaning it has no dents or holes. In infinite-dimensional spaces (spaces with infinitely many independent directions, used in analysis and physics), it builds two examples of such non-convex shapes. Both examples have the property that their missing part is a bounded, open, convex region.
- **Why it matters**: The known fact that in finite dimensions such sets must be convex makes these examples a clear contrast, and they show the situation is different in infinite dimensions. The text does not say more about its wider impact, so further significance is uncertain from this summary alone.
- **Background needed**: - Hilbert space: a generalized space with a notion of length and angle, possibly with infinitely many dimensions.
- Chebyshev set: a set in which every point outside it has exactly one closest point inside the set.
- Convex set: a set where the straight segment between any two of its points stays inside the set.
- Complement: everything in the space that is not in the set.
- Separable vs. nonseparable: whether the space has a countable set of points that is dense; ℓ² denotes a standard space of square-summable sequences.
- Infinite-dimensional: the space needs infinitely many independent coordinates to describe points. · level: research-level

<details><summary>Original abstract</summary>

We construct two nonconvex Chebyshev sets. The first lies in the nonseparable real Hilbert space $\ell^2(\mathbb{R}\times\mathbb{R};\mathbb{R})$ and the second in the separable real Hilbert space $\ell^2(\mathbb{N};\mathbb{R})$, both with their standard norms. Each set has bounded open convex complement. It follows that every infinite-dimensional real Hilbert space contains a nonconvex Chebyshev set.

</details>

## Complex analysis

### [Nevanlinna theory for prescribed balls on complex manifolds](https://arxiv.org/abs/2612.13081)
*Mingjin Li* · `math.CV` · arXiv:2612.13081v1 · relevance 0.09

- **In one sentence**: The paper studies how the choice of balls used to count preimages affects the first and second main theorems of Nevanlinna theory on complex manifolds, giving ramified second main theorems, defect and uniqueness results, and criteria for estimates on Riemann surfaces and for Finsler-metric settings.
- **In plain words**: The paper is about a classical way of measuring how often a complex-valued map hits certain values, where the "counting region" (a ball defined by a chosen distance-like function) can be changed. The authors show how the error terms in the main theorems depend on that choice, and they identify an exact coefficient for a logarithmic term in one setting. They also give criteria for when certain estimates hold, plus an example on complex space showing a particular discrepancy can occur.
- **Why it matters**: Nevanlinna theory is a long-standing area that links value distribution of meromorphic functions to geometry, so clarifying how the counting balls affect the error terms is a technical refinement of that theory. The text does not indicate wider applications, so its broader significance is uncertain.
- **Background needed**: - Meromorphic map: a function of several complex variables that can have poles, viewed as a map into a projective space.
- Nevanlinna theory: the study of how often such a map takes given values, measured by counting functions and a characteristic function T.
- Main theorems: the first and second main theorems are inequalities bounding these counts; the second includes an error term.
- Ample line bundle: a geometric object giving a notion of positive "size" used to define the characteristic.
- Plurisubharmonic function: a complex analogue of convexity, used here for a squared distance.
- Exhaustion and compactification: a function growing to infinity toward the edge of a space, and a way of adding boundary to make it compact.
- Complete metric and Finsler metric: ways of measuring length on a space; a Finsler metric generalises a Riemannian one.
- Defect and uniqueness: a defect measures values a map misses; a uniqueness theorem says a function is determined by its preimages of a few values. · level: research-level

<details><summary>Original abstract</summary>

We study the dependence of the first and second main theorems on the balls used to count inverse images. On balls of a complex norm whose square is \(C^2\) off the origin, we prove a ramified second main theorem for meromorphic maps of maximal rank with error \(O(\log(2+T_{f,A}))\), where \(T_{f,A}\) is the characteristic of \(f\) for an ample line bundle \(A\). Truncating multiplicities gives weighted defect bounds and, for scalar functions, a five-value uniqueness theorem. For an exhaustion with logarithmic growth along the boundary \(E\) of a smooth projective compactification \(X\), we identify the optimal coefficient of \(2\log r\) in the source term with \((K_X+E)\cdot p^{m-1}\), where \(p\) is the boundary class and \(m=\dim X\). Its sign characterizes the bounded-error estimate for extendible maps and the relative estimate for all full-rank holomorphic maps on balls of a compactifiable finite projection. On open Riemann surfaces we give an area and fiber criterion for a fixed function to satisfy the truncated estimate for every complete conformal metric. For a fixed complete complex Finsler metric and center in higher dimension, we characterize the relative estimate for nonextendible equidimensional maps by counts of sections and their first derivatives. An example on \(\C^m\) shows that even a smooth plurisubharmonic squared distance can produce a positive limiting discrepancy.

</details>

### [Bohr radius for Schur-Agler Class](https://arxiv.org/abs/2612.13534)
*Vasudevarao Allu, Ramesh Manna, Subhadip Pal* · `math.CV` · arXiv:2612.13534v1 · relevance 0.09

- **In one sentence**: The paper studies the Bohr-Agler radius for the Schur-Agler class on the unit polydisk, giving explicit upper and lower bounds, relating it to the classical Bohr radius, and extending the analysis to p-Bohr-Agler radii, Dixon's constant, the bidisk and the annulus.
- **In plain words**: The paper is about how far into a small region one can look at a bounded function of several complex variables and still be sure its power series has coefficients that add up to a controlled total. It builds on a recent definition by G. Knese for a class of such functions on the polydisk, and gives explicit upper and lower bounds for the associated radius. The authors also say the new lower bound improves an earlier known lower bound for the classical Bohr radius.
- **Why it matters**: Bohr-type radii are a long-standing topic linking power series coefficients to the size of the function, and sharper explicit bounds are the usual measure of progress in this area. The text reports a bound improvement and an estimate for Dixon's constant, but the size of the improvement and the exact statements are not given in the text provided, so the significance is best judged from the full paper.</why>
<parameter name="background">- Holomorphic function: a complex-valued function that is smooth in the complex sense, locally given by a power series.
- Unit polydisk: the set of points in complex d-dimensional space whose coordinates each have absolute value less than 1.
- Bohr radius: the largest radius r such that, for every bounded function with sup norm at most 1, the sum of absolute values of its power series terms stays at most 1 on the disk of radius r.
- Schur-Agler class: a class of functions defined via operator-theoretic (matrix-valued) conditions, used as a multivariable analogue of the Schur class of bounded functions.
- Agler norm: a norm on functions defined through operator realizations, the reference norm for the Schur-Agler class.
- p-Bohr radius: a variant where the sum of coefficient terms is measured with an exponent p.
- Dixon's constant: a constant from Bohr-type inequalities for polynomials, here studied in the Agler norm setting.
- Bidisk and annulus: simpler two-dimensional domains on which analogous radii are studied.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

In this paper, we investigate two radii associated with bounded holomorphic functions on the unit polydisk $\mathbb{D}^d=\{z=(z_1,\dots,z_d)\in\mathbb{C}^d: |z_1|,\dots,|z_d|<1\}$. More precisely, we study the relationship between the well-known Bohr radius and the Bohr-Agler radius, which was recently introduced by G. Knese [{\it Proc. Amer. Math. Soc., Ser. B }12 (2025), 48--63] for Schur-Agler class on the polydisk $\mathbb{D}^d$. We prove explicit upper and lower bound for the Bohr-Agler radius in more general form. As a consequence of our main result, we show that new bound of Bohr-Agler radius improves the earlier known lower bound of Bohr radius. Further, we establish an upper estimate for Dixon's constant in the context of Agler norm of homogeneous polynomials. Inspired by G. Knese, our proof uses operator-theoretic realizations with coefficient estimates. By expressing the transfer-function realization formula through a word expansion, we obtain full control of the coefficients to determine the $p$-Bohr-Agler radius. In the final section, we study the $p$-Bohr radius of bidisk and the annulus.

</details>

## Operator algebras and spectral theory

### [Tensor products of maximal injective subalgebras](https://arxiv.org/abs/2612.12866)
*Lu Cui, Minghui Ma* · `math.OA` · arXiv:2612.12866v1 · relevance 0.22

- **In one sentence**: The paper proves that the tensor product of two maximal injective von Neumann subalgebras, each sitting inside a separable type II_1 factor, is itself maximal injective inside the tensor product of the two factors, answering a question of Popa.
- **In plain words**: This paper is about infinite-dimensional "matrix-like" algebras of operators, which mathematicians call von Neumann algebras. It concerns a question about when a particular kind of tidy, well-behaved piece sitting inside one such algebra can be combined with a similar piece from another algebra and still stay maximally well-behaved. The authors show that, under the stated conditions, the combined piece does keep this property, which answers a question posed by Popa.
- **Why it matters**: The result settles an open problem raised by Popa, a leading researcher in this area, so it matters to specialists in the structure of operator algebras. The abstract gives no wider applications, so beyond this specialist question its reach is unclear from the text alone.
- **Background needed**: - Von Neumann algebra: an algebra of bounded operators on a Hilbert space, closed under taking limits; think of it as a generalized, infinite-dimensional matrix algebra.
- Type II_1 factor: a von Neumann algebra with no nontrivial center and a trace that behaves like a continuous notion of dimension.
- Separable: has a countable dense subset; a mild size restriction.
- Injective subalgebra: a subalgebra that is "tame" in a precise sense, so that its structure is determined in a canonical way.
- Maximal injective: an injective subalgebra that cannot be enlarged while remaining injective.
- Tensor product: a way of combining two algebras into one larger algebra, analogous to forming pairs of independent systems.
- Popa: a researcher whose questions on subalgebras of II_1 factors have driven much of this area. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathcal M_j$ be a separable type $\mathrm{II}_1$ factor and let $\mathcal N_j\subseteq\mathcal M_j$ be a maximal injective von Neumann subalgebra for $j=1,2$. We show that the von Neumann algebra tensor product $\mathcal N_1\otimes\mathcal N_2$ is maximal injective in $\mathcal M_1\otimes\mathcal M_2$. This answers a problem of Popa for separable type $\mathrm{II}_1$ factors.

</details>

### [A Finitely Generated Inner Amenable Group Whose von Neumann Algebra Does Not Have Property Gamma](https://arxiv.org/abs/2612.12414)
*Han Li* · `math.OA` · arXiv:2612.12414v1 · relevance 0.21

- **In one sentence**: The paper constructs a finitely generated ICC inner amenable group whose group von Neumann algebra lacks property Gamma, answering an expectation of Vaes by modifying his arithmetic-based example using modules over F_2[t] and a single additive shift.
- **In plain words**: The paper is about a question on the borderline of group theory and operator algebras: can a group that is generated by finitely many elements, and that behaves in a certain "inner amenable" way, still produce a mathematical object (its group von Neumann algebra) without a specific structural feature called property Gamma. The author builds such a group, confirming a prediction made earlier by Vaes. The construction swaps the number-theoretic setup of Vaes' original example for a different algebraic setting.
- **Why it matters**: The result settles a question that an expert had flagged as expected, and it shows that finite generation can be achieved without losing inner amenability in this setting. The text does not say how far the method extends beyond this case, so its wider connections are unclear from the abstract alone.
- **Background needed**: - Group: a set of symbols with a rule for combining them, such as rotations or permutations.
- Finitely generated: all elements can be built from a finite list of basic elements.
- Amenable / inner amenable: a notion of "averaging" over a group that can be made fair; inner amenability refers to a version of this using conjugation (rearranging elements by sandwiching them).
- ICC (infinite conjugacy classes): every non-identity element has infinitely many conjugates.
- Von Neumann algebra: an algebra of bounded operators built from a group, used to model symmetries in quantum physics and analysis.
- Property Gamma: a technical condition on a von Neumann algebra saying it has a certain kind of "spread-out" central sequence; its absence is a sign of a rigid structure.
- Property (T): a rigidity property of groups that prevents certain deformations.
- Stable probability-measure-preserving action: a way a group acts on a probability space while preserving measure, in a stable form.
- F_2[t]: polynomials in one variable over the field with two elements, a standard algebraic setting. · level: research-level

<details><summary>Original abstract</summary>

We construct a finitely generated ICC inner amenable group whose group von Neumann algebra does not have property Gamma, confirming an expectation of Vaes. The construction replaces the arithmetic in Vaes' example by modules over $\F_2[t]$ and uses a single additive shift to achieve finite generation while preserving inner amenability. Property (T) and Vaes' large-atom argument rule out property Gamma. We also show that the group admits a free ergodic stable probability-measure-preserving action, preserving a further feature of Vaes' original example established by Kida.

</details>

## Algebra

### [On a finite group in which every non-supersolvable maximal subgroup is a QTI-subgroup](https://arxiv.org/abs/2612.12382)
*Jiangtao Shi, Fanghua Li* · `math.GR` · arXiv:2612.12382v1 · relevance 0.25

- **In one sentence**: The paper characterizes finite groups in which every non-supersolvable maximal subgroup is a QTI-subgroup (one whose subgroups all permute, in a sense, with every other subgroup under a quasi-transitive-type condition), and gives a description for even-order groups under analogous conditions on even-order or non-nilpotent maximal subgroups.
- **In plain words**: This is a pure mathematics paper about finite groups, which are collections of symmetries with a finite number of elements. It asks which groups have a particular property for all of their "large" building-block subgroups (those that are maximal and not supersolvable, meaning not built up in a simple layered way). The authors give a full classification of such groups, and a more detailed description for groups of even order.
- **Why it matters**: Classifying groups by how their maximal subgroups behave is a standard way group theorists learn the overall structure of finite groups. The text does not say what wider applications it has, so its significance beyond this area is unclear from the text alone.
- **Background needed**: - Finite group: a finite set of symmetries closed under composition.
- Subgroup, maximal subgroup: a smaller group inside G that cannot be enlarged within G without becoming all of G.
- Supersolvable group: a group that can be built from simple pieces in a chain with cyclic-type factors; a weaker form of solvability.
- Nilpotent group: a group whose structure is a direct product of groups of prime-power order.
- QTI-subgroup: a subgroup H such that for every subgroup K of G, every subgroup of H permutes-or-behaves-well with K in a defined sense; the exact definition is not given in the text, so consult the paper.
- Even order: the number of elements is divisible by 2. · level: research-level

<details><summary>Original abstract</summary>

We provide a complete characterization of a finite group $G$ in which every non-supersolvable maximal subgroup is a QTI-subgroup. Moreover, we obtain a complete description of a finite group $G$ of even order in which every non-supersolvable maximal subgroup of even order (or non-nilpotent maximal subgroup of even order) is a QTI-subgroup.

</details>

### [Bijectivity of the antipode and Gorenstein properties of noetherian braided Hopf algebras](https://arxiv.org/abs/2612.12991)
*Kuok Fai Chao, Xinan Dai, Feng Xu* · `math.QA` · arXiv:2612.12991v1 · relevance 0.19

- **In one sentence**: The paper studies when the antipode of a noetherian braided Hopf algebra R (realized via bosonization R#K) is bijective and establishes Auslander–Gorenstein and AS-Gorenstein properties of R, with injective dimensions tied to Gelfand–Kirillov dimension.
- **In plain words**: This is abstract algebra about structures that combine multiplication and a symmetry-type rule, called braided Hopf algebras. The authors ask when a key map inside these structures (the antipode) is reversible, and under what finiteness conditions the structure behaves well in terms of "Gorenstein" properties, which describe how its modules relate to projective building blocks. The text states conditions under which the answers are yes, but it gives no examples or verification details beyond the statements.
- **Why it matters**: The results give sufficient conditions under which a fairly broad class of noncommutative algebras has tidy homological behavior, with an explicit dimension formula. Its wider significance depends on the full proofs, which the summary does not show, so its reach beyond this setting is uncertain.
- **Background needed**: - Hopf algebra: an algebra with extra structure (comultiplication, antipode) generalizing symmetries of groups.
- Antipode: a map playing the role of taking inverses; "bijective" means it is reversible.
- Braided / Yetter–Drinfeld module: a generalized notion of symmetry that lets one build a Hopf algebra from a braided one via bosonization (R#K).
- Noetherian: every chain of ideals stabilizes; a finiteness condition.
- PI (polynomial identity): the algebra satisfies a polynomial rule as if it were commutative-like.
- Gorenstein / Auslander–Gorenstein: homological duality conditions on how modules have finite-length projective resolutions.
- Injective dimension and Gelfand–Kirillov dimension (GK dimension): a measure of "size" growth for algebras.
- Uniform dimension: a finiteness measure for modules. · level: research-level

<details><summary>Original abstract</summary>

Let $R$ be a braided Hopf algebra in the Yetter--Drinfeld category ${}^{K}_{K}\mathcal{YD}$ of a Hopf algebra $K$ over a field $k$. If both regular $R$-modules have finite uniform dimension, then the antipode of $R$ is bijective whenever the antipode of $K$ is bijective or the $K$-action on $R$ is locally finite. Over an arbitrary $K$, the prebraiding on Yetter--Drinfeld modules with locally finite action is invertible, and finite-dimensional Yetter--Drinfeld modules form a rigid braided monoidal category. If the bosonization $R\# K$ is noetherian PI, then $R$ is noetherian PI and Auslander--Gorenstein and satisfies the AS-Gorenstein condition both with respect to the augmentation and in the sense of Wu and Zhang. Its left and right injective dimensions equal $\operatorname{GKdim}_k(R\# K)-\operatorname{GKdim}_k K$. When $K$ is finite-dimensional, it suffices to assume that $R$ is noetherian PI; in this case $R$ is also GK-Cohen--Macaulay on both sides. We also establish Auslander--Gorenstein ascent and descent and Ext degree shifts for smash products with polycyclic-by-finite group algebras and enveloping algebras of finite-dimensional Lie algebras.

</details>

## Representation theory

### [On the canonical topological basis](https://arxiv.org/abs/2612.13179)
*G. Lusztig* · `math.RT` · arXiv:2612.13179v1 · relevance 0.16

- **In one sentence**: This paper proves a property of the canonical topological basis for a completed tensor square of the upper triangular part of a simply laced finite-type Drinfeld-Jimbo quantum group, a property the author had only sketched in his 1993 book.
- **In plain words**: This paper is about a special set of building blocks, called a basis, that mathematicians use to describe a family of algebraic objects called quantum groups. The author introduced this basis in a 1993 book, but only sketched one of its properties there. Here the author gives a full proof of that property.
- **Why it matters**: The text does not say what the property is or what it leads to, so its wider significance cannot be judged from this excerpt. Canonical bases of this kind are generally studied for their links to representation theory and related areas, but the paper itself does not spell out those connections here.
- **Background needed**: - Quantum group: an algebraic structure that deforms a classical symmetry group (such as a Lie group) using a parameter q.
- Drinfeld-Jimbo quantum group: the standard construction of such a quantum group, built from a Cartan matrix.
- Cartan matrix, simply laced, finite type: a grid of integers encoding a root system of a Lie algebra; "simply laced" and "finite type" restrict to the simplest cases.
- Upper triangular part (f): one of the pieces into which the quantum group is split.
- Basis: a set of building blocks from which every element can be built uniquely.
- Completion of a tensor product: enlarging the algebra of pairs of elements so that certain infinite sums make sense.
- Canonical topological basis: a basis with special invariance properties, adapted to a topology on the completed space. · level: research-level

<details><summary>Original abstract</summary>

Let f be the upper triangular part of the Drinfeld-Jimbo quantum group associated to a simply laced Cartan matrix of finite type. A canonical topological basis for a completion of the tensor product of f with itself was introduced in my 1993 book. In this paper we establish a property of this "basis" which was only sketched in that book.

</details>

### [Irreducibility of Thompson group $F$ representations from quantum $SO(3)$ categories](https://arxiv.org/abs/2612.12090)
*Valeriano Aiello* · `math.QA` · arXiv:2612.12090v1 · relevance 0.13

- **In one sentence**: The paper shows that, for loop parameter d at least 2, the through-string vacuum of a unitary quantum SO(3) category generates an irreducible subrepresentation of Thompson's group F built from the normalized trivalent vertex, and that two such subrepresentations are unitarily equivalent exactly when the categories share the same loop parameter.
- **In plain words**: This work studies a way of turning certain algebraic structures from quantum physics and knot-like diagrams into actions of Thompson's group F, a infinite group of symmetries of a certain kind of tree-like diagram. The text reports that, when a key number called the loop parameter is at least 2, the representation obtained is "irreducible," meaning it cannot be split into smaller pieces. It also reports that two such pieces match up (are equivalent in a precise sense) only when their underlying categories have the same loop parameter.
- **Why it matters**: The result gives a clean criterion for when these group actions are indecomposable and when two of them are the same, which helps classify them. The text does not say what further applications it may have, so any wider connections should be treated as unverified.
- **Background needed**: - Thompson's group F: an infinitely generated group of piecewise-linear maps of an interval, often studied through tree diagrams.
- Unitary representation: a way of letting a group act by reversible, length-preserving transformations on a space of vectors.
- Irreducible: cannot be broken into smaller invariant pieces; the building block of a representation.
- Unitary equivalence: two representations are essentially the same up to a change of coordinates that preserves lengths.
- Quantum SO(3) category: an algebraic framework from quantum groups and knot theory, with diagrams built from strands and trivalent vertices.
- Loop parameter d: a number (the "value of a closed loop") that controls the category; the text's results depend on d being at least 2.
- Vacuum / through-string: the trivial object and a basic strand diagram that generates the representation. · level: research-level

<details><summary>Original abstract</summary>

Vaughan Jones's machinery associates a unitary representation of Thompson's group $F$ to the normalized trivalent vertex of a unitary quantum $SO(3)$ category. When the loop parameter $d$ is at least $2$, the through-string vacuum generates an irreducible subrepresentation. Two such subrepresentations are unitarily equivalent if and only if the corresponding categories have the same loop parameter.

</details>

## Number theory

### [Rings of hyperelliptic and Siegel modular forms of genus three](https://arxiv.org/abs/2612.13191)
*Fabien Cl\'ery, Gerard van der Geer* · `math.AG` · arXiv:2612.13191v1 · relevance 0.34

- **In one sentence**: The paper determines the full ring of scalar-valued modular forms on the moduli space of genus-three hyperelliptic curves, giving 26 generators, shows the ring is Cohen-Macaulay, and notes its use for the ring of degree-three Siegel modular forms.
- **In plain words**: The paper studies a family of geometric shapes (curves of genus three that are "hyperelliptic", meaning they have a special two-to-one map onto a simple line-shaped curve) and the functions that behave nicely across that family. The authors work out a complete list of 26 basic building-block functions from which all such functions can be built. They also show the resulting algebraic structure has a regularity property called Cohen-Macaulay, which the text says can be used to determine the analogous ring for Siegel modular forms of degree three.
- **Why it matters**: Finding an explicit generating set and showing good algebraic structure is a concrete, checkable result in this area. Its stated application is to Siegel modular forms of degree three, a central object in number theory, though the text itself does not spell out further consequences.
- **Background needed**: - Modular forms: highly symmetric functions on a space of shapes or lattices, studied in number theory.
- Moduli space: the space whose points are the isomorphism classes of a family of geometric objects (here, curves).
- Genus: the number of "holes" in a surface; genus three curves are the setting here.
- Hyperelliptic curve: a genus-three curve with a special two-to-one map to the line, which makes it simpler to describe.
- Ring of modular forms: all such functions, closed under addition and multiplication; a "generating set" is a finite list from which every element is built.
- Cohen-Macaulay: a technical algebraic regularity condition on a ring, indicating it is well-behaved.
- Siegel modular forms: a higher-dimensional generalization of modular forms. · level: research-level

<details><summary>Original abstract</summary>

We determine the ring of scalar-valued modular forms on the moduli space of hyperelliptic curves of genus three. We give 26 generators and show that this ring is a Cohen-Macaulay ring. It can be used to determine the ring of Siegel modular forms of degree three.

</details>

### [Jacobi forms and Siegel modular forms of half-integral weight for higher levels](https://arxiv.org/abs/2612.12614)
*Tomoyoshi Ibukiyama* · `math.NT` · arXiv:2612.12614v1 · relevance 0.26

- **In one sentence**: The paper extends the known correspondence between index-one Jacobi forms for the full Jacobi group and plus-space Siegel modular forms of half-integral weight and level 4, to congruence subgroups of arbitrary level N, via a Hecke-equivariant isomorphism covering holomorphic and skew-holomorphic forms, any degree, vector-valued weights and characters.
- **In plain words**: This paper deals with two families of special functions that mathematicians use to study symmetries of higher-dimensional shapes and number patterns. For a long time it has been known that one family (Jacobi forms of index one, full level) matches up with a special subspace of the other family (Siegel modular forms of half-integral weight, level 4). The authors extend this matching to a much wider setting, with a general level N and more general types of symmetry, and show the correspondence respects the Hecke operators, which are the standard tools that act on these functions.
- **Why it matters**: Dictionaries that translate between two families of modular objects let results proved in one setting be transferred to the other, which is why such correspondences are studied. The text itself does not show specific applications, so the broader impact is uncertain from this abstract alone.
- **Background needed**: - Modular forms: highly symmetric complex functions under a group of transformations, central to number theory.
- Level N: a congruence condition that restricts the symmetry group to matrices with certain entries divisible by N; larger level means a more restricted group.
- Siegel modular forms: generalizations of modular forms to several complex variables (the "degree" counts the number of variables).
- Jacobi forms: functions of both a complex variable and a modular variable, with an "index" controlling their transformation behaviour.
- Half-integral weight: a weight that is a half-odd-integer, a finer grading of how forms transform.
- Plus-subspace: a special subspace cut out by a symmetry condition, here the one matching Jacobi forms.
- Hecke equivariant: the correspondence commutes with Hecke operators, the standard families of operators acting on these spaces.
- Skew-holomorphic: a variant where one part of the function is complex-conjugated. · level: research-level

<details><summary>Original abstract</summary>

It is well known that the space of Jacobi forms of index one for the full Jacobi group of any degree correspond bijectively with the plus-subspace of Siegel modular forms of half-integral weight of level $4$. We generalize this completely to the case of congruence subgroups of any level $N$. That is, we will show a Hecke equivariant correspondence between holomorphic or skew-holomorphic Jacobi forms of $\Gamma_0(N)$ of index one and the plus-subspace of Siegel modular forms of half-integral weight of $\Gamma_0(4N)$ of any degree including the case of any vector valued weight and with characters.

</details>

## Algebraic geometry

### [The ADHM construction as an equivalence of derived categories](https://arxiv.org/abs/2612.12309)
*S{\o}ren Gammelgaard* · `math.AG` · arXiv:2612.12309v1 · relevance 0.36

- **In one sentence**: The paper defines a category of "freely framable" sheaves on P^2 and proves it is derived equivalent to the module category of the ADHM quiver algebra, with the equivalence realised by HRS-tilting relative to explicit torsion theories on both sides.
- **In plain words**: This is a pure mathematics paper about two different mathematical settings that describe the same underlying structure: geometric objects (sheaves) on the projective plane, and algebraic objects (modules over a quiver algebra). The authors show that the two settings are equivalent in the derived sense, meaning their associated higher-level structures match, and they build the translation explicitly using a known tilting procedure.
- **Why it matters**: The ADHM quiver is tied to the classical description of instantons (solutions in gauge theory), so the link between sheaves on P^2 and this quiver algebra may matter to researchers in algebraic geometry and mathematical physics. The abstract alone does not say how far the results reach beyond this setting, so the wider significance is uncertain.
- **Background needed**: - Sheaves: a way of attaching algebraic data consistently across a geometric space, such as the projective plane P^2 (the plane with points at infinity added).
- Quiver: a directed graph with vertices and arrows; a quiver algebra is built from paths along it, and its modules are the algebraic objects of interest.
- ADHM quiver: a specific quiver introduced to describe instantons (special solutions in gauge theory on four-dimensional space).
- Derived equivalence: a strong sameness between two categories that preserves their higher homological structure, not just their objects.
- Tilting (HRS-tilting): a method, due to Happel, Reiten and Smalø, of building a new abelian category from an old one using a pair of compatible subcategories called a torsion theory.
- Category: a collection of objects and the structure-preserving maps between them. · level: research-level

<details><summary>Original abstract</summary>

We define the category of freely framable sheaves on $\mathbb P^2$, and show that this category is derived equivalent to the category of modules of the ADHM quiver algebra. We also show that this derived equivalence is realised through HRS-tilting with respect to explicit torsion theories in either category.

</details>

### [On log canonical locally free foliations: local characterisation and relative resolution](https://arxiv.org/abs/2612.13506)
*Andr\'e Belotto da Silva, Calum Spicer* · `math.AG` · arXiv:2612.13506v1 · relevance 0.15

- **In one sentence**: The paper gives a local characterisation of log canonical, locally free foliation singularities, generalising a criterion of McQuillan and Panazzolo, and reports partial results on reducing foliation singularities to simple or log canonical locally free ones.
- **In plain words**: The paper studies "foliations," which are ways of splitting a space into families of parallel curves or surfaces, and focuses on how they behave at special points where they become messy. The authors find a way to recognise one mild class of such messy points by a local test, extending an earlier known test. They also report partial progress on simplifying the messy points into simpler, well-understood ones.
- **Why it matters**: Simplifying singularities is a standard goal in algebraic geometry, and foliations link to the classification of spaces and to the study of how families of curves behave. The abstract only states that the results are partial, so the wider reach is unclear from the text alone.
- **Background needed**: - Algebraic geometry: the study of shapes defined by polynomial equations.
- Singularity: a point where a shape is not smooth, like the tip of a cone.
- Foliation: a decomposition of a space into a family of disjoint sub-shapes (leaves), similar to lines of a flow.
- Log canonical: a mild condition on how singular a space or foliation is, measured by a standard numerical bookkeeping.
- Locally free: a condition describing the local algebraic structure of the foliation, requiring it to look simple in small neighbourhoods.
- Resolution (reduction) of singularities: replacing a messy space with a better-behaved one by a sequence of controlled changes. · level: research-level

<details><summary>Original abstract</summary>

We provide a characterisation of log canonical and locally free foliation singularities, generalising a well-known criterion due to McQuillan-Panazzolo. We also establish some partial results on reduction of singularities of foliations to simple singularities and to log canonical and locally free foliation singularities.

</details>

## Topology

### [Notions of Rank for Persistent Homotopy](https://arxiv.org/abs/2612.13321)
*Neha Kanaginhal, Yulin Song, Isaac Ren et al.* · `math.AT` · arXiv:2612.13321v1 · relevance 0.18

- **In one sentence**: The paper defines two new rank-type invariants for persistent fundamental groups, the finite-quotient Q-rank and the free-quotient corank, and studies their structure, stability, algorithms and distinguishing power.
- **In plain words**: The paper is about tracking shapes as they grow, using the fundamental group (a way of recording loops in a space) rather than the more common homology counts. The authors propose two numerical summaries of how these loop structures evolve across a growing sequence of spaces. They describe their properties, show one of them can be summarized in a barcode with stability guarantees like those in standard persistent homology, and report algorithms and computational experiments.
- **Why it matters**: Standard persistent homology is built on abelian (commutative) structures, which lose information that the nonabelian fundamental group keeps, so extending it is a natural but hard step. The work may matter for topological data analysis that needs finer shape information, though the text alone does not show how widely it will be used.
- **Background needed**: - Persistent homology: tracking topological features (components, loops, voids) across a sequence of spaces at increasing scales, summarized in barcodes.
- Rank invariant: a count of how many features persist between two scales; the classical version uses homology over a field.
- Fundamental group: the group of loops in a space up to continuous deformation; it is generally nonabelian, meaning the order of combining loops matters.
- Finite group quotient: simplifying a group by mapping it onto a finite group, losing detail but keeping computable information.
- Free group and corank: a free group is one with no relations among its generators; corank measures how much free structure a group has in a geometric-group-theory sense.
- Stability: small changes in input data cause only small changes in the summary. · level: research-level

<details><summary>Original abstract</summary>

The rank invariant is a fundamental tool in persistent homology, which provides a numerical summary of the evolution of topological features over a filtration. Extending this notion to persistent homotopy presents theoretical and computational challenges due to the nonabelian structure of fundamental groups. We introduce two complementary notions of rank for persistent fundamental groups based on finite and free group quotients: the $Q$-rank and the corank. The $Q$-rank is parameterized by a finite group $Q$ and extracts information from homomorphisms into $Q$; it generalizes the classical homological rank invariant over prime fields. We give its structural properties and show that it admits a weighted barcode representation satisfying stability guarantees analogous to those of classical persistent homology. We also adapt the notion of corank from geometric group theory to the persistence setting, which captures complementary information through free quotients, but exhibits fundamentally different structural properties. We develop algorithms for computing both invariants, analyze their computational complexity, and study their distinguishing power through theoretical examples and computational experiments. Our work provides mathematical and computational foundations for rank-based approaches to nonabelian persistence.

</details>

### [Homotopy invariance of configuration spaces I: Highly connected manifolds](https://arxiv.org/abs/2612.11876)
*Najib Idrissi* · `math.AT` · arXiv:2612.11876v1 · relevance 0.10

- **In one sentence**: The paper proves that unordered-or-ordered configuration spaces of up to c points in c-connected closed smooth d-manifolds (c≥2, d≥3) are homotopy invariant, with compatible equivalences, extends this to graphical configuration spaces over finite chordal graphs, and identifies equivalent Postnikov truncations in a stated range.
- **In plain words**: This paper studies configuration spaces: the spaces formed by placing a fixed number of distinct points inside a shape (a manifold) without letting them collide. It shows that, for shapes that are highly connected (have no simple holes up to a certain dimension), these spaces depend only on the shape's homotopy type, meaning they stay the same when the shape is deformed by continuous stretching and squeezing that does not tear it. The authors also show that the spaces match in a range of low-dimensional "shape summaries" called Postnikov truncations.
- **Why it matters**: Configuration spaces are a central object in topology, and knowing which features depend only on homotopy type gives a more tractable way to compute them. The text does not say what applications this has beyond the topic itself, so its wider significance is unclear from the text alone.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space, such as a sphere or a surface.
- Configuration space: the space of ways to place c distinct labelled points in a manifold without collisions.
- Homotopy equivalence: a continuous deformation-based notion of two spaces having the same essential shape.
- c-connected: having no nontrivial "holes" or loops of dimension up to c.
- Postnikov truncation: a staged approximation of a space that keeps its homotopy information only up to a given dimension.
- Chordal graph and clique number: graph-theoretic terms; a clique is a fully connected subset of vertices, and the clique number is the largest such subset size. · level: research-level

<details><summary>Original abstract</summary>

We prove homotopy invariance of configuration spaces up to $c$ points for $c$-connected closed smooth $d$-manifolds, where $c\geq2$ and $d\geq3$. The homotopy equivalences we construct are compatible up to homotopy with point-forgetting maps, permutations, and the inclusions into ambient products. It also extends to graphical configuration spaces indexed by finite chordal graphs with clique number at most $c$. For $c\geq1$, we also prove that the configuration spaces have equivalent Postnikov truncations in degree $(\max(2,c)+1)(d-2)$ in every arity.

</details>

## Dynamical systems

### [The Borel complexity of conjugacy for minimal compact systems](https://arxiv.org/abs/2612.11836)
*Xinan Dai, Wenhao Deng, Yingdong Shi et al.* · `math.LO` · arXiv:2612.11836v1 · relevance 0.11

- **In one sentence**: The paper shows that topological conjugacy of minimal compact metrizable systems and the universal orbit equivalence relation from Polish group actions are Borel bireducible, confirming complexity predicted by Sabok's conjecture, via a reduction from the homeomorphism relation on compacta.
- **In plain words**: This paper is about how hard it is to decide when two repeating, mixing-type dynamical systems are essentially the same. The authors show that this question is as hard as possible among a broad class of such comparison problems, which matches a prediction made earlier by Sabok. They do this by encoding arbitrary compact shapes into the systems and tying the sameness question back to whether those shapes are the same.
- **Why it matters**: It settles, according to the text, a complexity question that was predicted in the literature (Sabok's conjecture), so it matters for anyone studying how classification problems in dynamics compare to those in descriptive set theory. Its wider connections are not discussed in the text, so I am unsure how far the technique reaches beyond this setting.
- **Background needed**: - Dynamical system: a rule that moves points of a space forward in time; "minimal" means every orbit is dense.
- Topological conjugacy: two systems are the same if a continuous, invertible change of coordinates maps one onto the other while respecting the dynamics.
- Compact metrizable space: a bounded, closed, shape-like space with a distance measure; "compacta" are such spaces.
- Borel reduction and bireducibility: a way to say one classification problem is no harder than another, and vice versa, using well-behaved (Borel) maps.
- Orbit equivalence relation from a Polish group action: points are related when a group action can move one to the other.
- Cantor minimal system: a minimal dynamical system on the Cantor set (a totally disconnected space).
- Measure-preserving map: a map that keeps the sizes (measures) of sets unchanged. · level: research-level

<details><summary>Original abstract</summary>

We establish the Borel bireducibility of the topological conjugacy relation on minimal compact metrizable systems and the universal orbit equivalence relation arising from Polish group actions, thereby confirming the complexity predicted by Sabok's conjecture. Our proof constructs a Borel reduction from the homeomorphism relation on compacta by encoding compact spaces into nondegenerate connected components of minimal dynamical systems. Using a relative extension theorem, we obtain measure-preserving homeomorphisms between the associated continua. Hall's theorem is applied to construct permutations of representatives of finite partitions of equal measure, with uniformly vanishing approximation errors. These permutations are implemented by symmetries of a fixed Cantor minimal system that commute with its dynamics and are extended to conjugacies via a graph-closure construction associated with an observable. The reverse implication follows by recovering the original compactum from the topology of a nondegenerate connected component.

</details>

### [Rates of memory loss for infinite measure preserving intermittent maps](https://arxiv.org/abs/2612.12807)
*Alexey Korepanov, YuTong Wei* · `math.DS` · arXiv:2612.12807v1 · relevance 0.11

- **In one sentence**: The paper estimates rates of memory loss in total variation for Liverani-Saussol-Vaienti intermittent maps, including the case where the physical invariant measure is infinite, with the results conditional on rigorous numerics from a companion work.
- **In plain words**: The paper studies how quickly a simple chaotic map "forgets" where it started. Two different starting spread-out distributions of points are pushed forward by the map, and the question is how fast their difference shrinks. The authors do this for a specific family of maps, including the case where the long-run measure of the system has infinite total size, which the text says has not been quantified before for such systems.
- **Why it matters**: Memory loss is a basic measure of chaos, so sharp rates for systems at the edge between finite and infinite measure are of interest to specialists. The text notes the results depend on rigorous numerical computations from a companion paper, and the proof is described as narrow and complicated, so the scope is limited to these specific maps.
- **Background needed**: - Dynamical system: a rule that repeatedly moves points in a space, here a map on an interval.
- Invariant measure: a way of measuring size of sets that the map leaves unchanged; "physical" means it describes typical long-run behaviour.
- Infinite vs. finite measure: if the total size is infinite, the usual probability tools do not apply directly.
- Intermittent map: a map that behaves mostly regularly but occasionally gets trapped near a fixed point, so long quiet stretches alternate with bursts of chaos.
- Total variation distance: a standard way of measuring how different two probability distributions are.
- Memory loss: the decay of that distance as the map is applied repeatedly.
- Rigorous numerics: computer calculations with guaranteed error bounds, used here as an input to the proof. · level: research-level

<details><summary>Original abstract</summary>

We estimate memory loss for the family of Liverani-Saussol-Vaienti (LSV) intermittent maps, including when the physical invariant measure is infinite. Memory loss is a basic measure of chaos: it describes decay of the distance between two initial probability measures, evolved by the dynamics, in total variation. Memory loss is known to occur in the abstract generality of nonsingular exact dynamical systems, and it has been carefully estimated for probability measure preserving systems. Yet, to the best of our knowledge, this is the first quantification of memory loss for infinite measure preserving systems, other than null recurrent Markov chains. Our results are specific to LSV maps and are conditional on rigorous numerics from Korepanov-Wei-Wormell'26. The proof is thus narrow and complicated, but it implements the only strategy we know to yield sharp and uniform rates at the boundary between the finite and infinite measure regimes.

</details>

## Combinatorics

### [Maximal cliques in random graphs and hypergraphs: asymptotic enumeration, oscillations, localisation, and concentration](https://arxiv.org/abs/2612.12778)
*Olivier Bodini (LAGA)* · `math.CO` · arXiv:2612.12778v1 · relevance 0.16

- **In one sentence**: Asymptotic counts, fluctuations, and concentration of maximal cliques in the random r-uniform hypergraph G(r)(n,p), with a sharp treatment for graphs (r = 2) and a claimed disproof of a Sakurai–Tokushige conjecture for r ≥ 3.
- **In plain words**: The paper studies random networks: start with n points and connect each group of r points independently with probability p (r = 2 gives ordinary graphs). It counts "maximal cliques," meaning groups that are fully connected and cannot be extended by adding any other point. The authors give a precise estimate of the expected number of these groups, and show how that expectation wobbles as n grows and that typical counts stay close to their average.
- **Why it matters**: Counting maximal cliques in random structures is a basic question in probabilistic combinatorics, and the text reports that a previously proposed conjecture about hypergraphs is false for every r ≥ 3. The wider significance beyond this subfield is not discussed in the text, so I am not sure how far the results reach.
- **Background needed**: - Graph: points (vertices) joined by links (edges). A clique is a set of points all linked to each other; a maximal clique cannot be enlarged.
- Random graph G(n,p): each possible link is present independently with probability p.
- Hypergraph: like a graph but edges can join r points at once (r-uniform).
- Expected value and concentration: the average of a random count, and whether actual values cluster tightly around that average.
- Asymptotic (1+o(1) factor): the estimate is correct up to a factor that tends to 1 as n grows.
- Lattice sum and fractional part: a sum over integer grid points, and the part of a number after its decimal point; oscillation means the quantity rises and falls periodically in this fractional part.
- L1 convergence: the ratio of the actual count to its expectation tends to 1 on average in absolute difference. · level: research-level

<details><summary>Original abstract</summary>

We study the number M (r) n of maximal cliques of the random r-uniform hypergraph G (r) (n, p), where r $\ge$ 2 and p $\in$ ]0, 1[ are fixed; r = 2 is the Erd\H{o}s-R{\'e}nyi random graph G(n, p). For graphs, we determine E(M n ) up to a factor 1 + o(1) as an explicit finite lattice sum, refining the estimate of Sakurai and Tokushige; we show that ln E(M n ) oscillates at the scale ln ln n, that almost all maximal cliques have one of two consecutive sizes close to log n -log log log n, where log = log 1/p , and that M n is concentrated. For hypergraphs with r $\ge$ 3, the picture is different. Let K n be the real solution of ln(1/p) (___ Kn r-1 )___ = ln n. We show that almost all maximal cliques have size n ) up to a factor 1 + o(1) as a sum of two explicit terms, and we show that ln E(M (r) n ) oscillates at the much larger scale (ln n) (r-2)/(r-1) , with a profile 1 2 $\theta$(1 -$\theta$) in the fractional part $\theta$ of K n . The leading term is r-1 r (___ (r-1)! ln(1/p) )___ 1/(r-1) (ln n) r/(r-1) , which disproves a conjecture of Sakurai and Tokushige for every r $\ge$ 3. Finally, M (r) n /E(M (r) n ) $\rightarrow$ 1 in L 1 for every r $\ge$ 2.

</details>

### [A combinatorial Dold theorem with a combinatorial proof](https://arxiv.org/abs/2612.13068)
*Pritam Chandra Pramanik* · `math.CO` · arXiv:2612.13068v1 · relevance 0.09

- **In one sentence**: The paper states a purely combinatorial version of Dold's theorem for Z_p-simplicial complexes and proves it without homology, homotopy, or other continuous-topology tools, unifying several Z_p-Borsuk-Ulam and Tucker-type results.
- **In plain words**: This paper is about a known topology theorem, Dold's theorem, which is used to prove results about how shapes and symmetric arrangements must behave. The authors restate it in purely counting-and-structure terms, with no appeal to continuous shapes or topology. They prove this restated version directly, and they say it covers several existing results in one statement.
- **Why it matters**: Many results in topological combinatorics currently rely on topology to be proved, so a self-contained combinatorial proof could make them more accessible and clarify what they really depend on. The text does not say what further consequences this may have, so its wider impact is uncertain.
- **Background needed**: - Simplicial complex: a space built from points, line segments, triangles and their higher-dimensional analogues, glued together combinatorially.
- Z_p (integers modulo a prime p): a symmetry group acting on the complex, where applying the symmetry p times returns to the start.
- Dold's theorem: a classical topology result about when symmetric maps between spaces must exist or fail to exist.
- Borsuk-Ulam and Tucker-type results: discrete or topological statements that force a symmetric labelling or map to have a special point or path.
- Topological combinatorics: the field that uses topological tools to solve discrete counting and existence problems. · level: research-level

<details><summary>Original abstract</summary>

The classical Dold theorem is an important topological result with several applications to purely combinatorial problems in topological combinatorics. Therefore, it is of great interest to have a purely combinatorial treatment of Dold's theorem. In this paper, we formulate a combinatorial version of Dold's theorem for $\mathbb{Z}_p$-simplicial complexes and provide a purely combinatorial proof, that is, our formulation and proof do not involve homology, homotopy, or any notion from continuous topology. This combinatorial version provides a unified combinatorial generalization of several $\mathbb{Z}_p$-Borsuk-Ulam or Tucker-type results used in topological combinatorics.

</details>

## Numerical analysis

### [Arbitrarily high-order structure-preserving parametric finite element methods for solid-state dewetting in three dimensions](https://arxiv.org/abs/2612.12545)
*Dongmin Wang* · `math.NA` · arXiv:2612.12545v1 · relevance 0.19

- **In one sentence**: The paper builds arbitrarily high-order, structure-preserving parametric finite element schemes for three-dimensional isotropic solid-state dewetting on a flat substrate, using a conformal local pullback reformulation, Runge--Kutta time stepping, and a predictor--corrector variant.
- **In plain words**: The paper studies how a thin solid film on a flat surface can break up and pull back into separate droplets, a process called solid-state dewetting, when it is heated and surface tension drives it. The authors rewrite the moving-boundary equations on a fixed reference surface and compute their evolution with high-accuracy numerical methods. They report that the schemes conserve the film's volume and do not increase the interface energy, though a second, simpler scheme gives up exact volume conservation.
- **Why it matters**: Simulating how films break up into droplets matters for making thin-film devices and coatings, where the shape of the pattern affects performance. The paper's emphasis on preserving physical quantities such as volume and energy is a numerical-analysis concern; the text does not show how the methods compare with existing approaches in practice.
- **Background needed**: - Solid-state dewetting: a solid thin film, when heated, changes shape to reduce surface energy and can split into islands or droplets, without melting.
- Sharp-interface model: the film's boundary is treated as a thin curve or surface evolving under geometric rules, rather than a smeared-out density field.
- Finite element method: a standard way to solve partial differential equations by splitting a domain into small pieces (elements) and approximating the solution on each.
- Parametric / isoparametric elements: the boundary is described by mapping from a simple reference shape, so curved surfaces are represented more accurately.
- Runge--Kutta collocation methods: a family of time-stepping schemes; their order describes how fast errors shrink as the time step gets smaller.
- Structure-preserving: the numerical scheme is designed to keep exact properties of the continuous model, such as volume conservation and energy decrease.
- Conformal pullback: a change of coordinates on a fixed surface that keeps angles locally unchanged, from the cited prior work (Bao et al., 2026).
- Predictor--corrector: a two-stage step where an approximate guess is refined by a cheaper solve. · level: research-level

<details><summary>Original abstract</summary>

We develop arbitrarily high-order structure-preserving parametric finite element methods for three-dimensional isotropic solid-state dewetting (SSD) on a flat substrate. Using the conformal local pullback framework (Bao et al, 2026), we reformulate the sharp-interface model of SSD on a fixed reference surface. For smooth interfaces of disk topology, we prove that the pullback system enforces conformality and leads to the original sharp-interface model. Isoparametric finite elements and Runge--Kutta collocation methods are used in discretization. With averaged surface and boundary normal--Jacobian vectors, the scheme conserves film volume and dissipates interfacial energy for algebraically stable methods. We also develop a robust, energy-stable predictor--corrector scheme with finitely many Picard steps as predictors, followed by one linear corrector. Its linear systems are well--posed under stated conditions, although exact volume conservation is generally lost. Numerical tests with Gauss--Legendre and Radau IIA methods show the expected orders and evolutions.

</details>

### [Two-level preconditioning with Matrix-free NGOs](https://arxiv.org/abs/2612.13032)
*Hugo Melchers, Michael Abdelmalik, Barry Koren* · `math.NA` · arXiv:2612.13032v1 · relevance 0.16

- **In one sentence**: The paper proposes a computationally cheaper neural-operator architecture, derived from the Neural Green's Operator, that can be constrained to be symmetric and/or positive-definite and used as a preconditioner for Krylov solvers of discretised linear PDEs, trained via the method of manufactured solutions without generating PDE solution data.
- **In plain words**: Large simulations of physical systems, such as heat flow or pressure in materials, often boil down to solving huge systems of equations, and iterative solvers need a helper called a preconditioner to converge quickly. This paper builds a neural network that learns such a helper for a class of these equations, and it is designed so that it can be used with standard iterative solvers. The authors report that the resulting preconditioners are competitive with standard numerical methods.</plain>
<parameter name="why">Faster solvers for partial differential equations matter across science and engineering, and training that needs no pre-solved reference solutions could lower the cost of building such tools. The text reports competitiveness with standard methods rather than clear superiority, so its practical gain is not established from this abstract alone.
- **Background needed**: - Partial differential equation (PDE): an equation relating a function to its rates of change in space, used to model heat, fluid flow, and similar physics.
- Discretisation: replacing a continuous problem with a finite grid-based system of equations.
- Iterative (Krylov) solver: a method that refines an approximate answer step by step for large linear systems.
- Preconditioner: an approximate inverse applied to a system to make an iterative solver converge in fewer steps.
- Symmetric positive-definite: a matrix property that many solvers require to work reliably.
- Neural operator: a neural network that learns a mapping between functions, here approximating the solution operator of a PDE.
- Green's operator: a mathematical tool giving the response of a linear PDE to a source term.
- Method of manufactured solutions: choosing a solution first and deriving the matching right-hand side, so training data needs no numerical PDE solves. · level: research-level

<details><summary>Original abstract</summary>

This work considers the use of neural operators as preconditioners for discretised linear partial differential equations. We present a neural operator architecture that is based on the Neural Green's Operator (NGO), but is computationally more efficient. The operator architecture can be restricted to be symmetric, positive-definite, or both, allowing for effective use in preconditioned Krylov methods that place such requirements on the preconditioner. The neural operators are trained using a training strategy based on the method of manufactured solutions, which does not require solving any PDE as part of the training data generation. The resulting neural-operator-based preconditioners are found to be competitive with standard numerical methods.

</details>

## Logic and foundations

### [An ETCS Foundation for large sets over New Foundations with Ur-elements](https://arxiv.org/abs/2612.11825)
*Zuhair Al-Johar* · `math.LO` · arXiv:2612.11825v1 · relevance 0.15

- **In one sentence**: Relative to ZFC's consistency, the paper builds an expansion of New Foundations with urelements (NFU) whose category of coded set-functions satisfies Lawvere's ETCS with Choice, and it reports a Lean formalization and a consistency proof via signed tableaux.
- **In plain words**: This paper is about foundations of mathematics: whether the idea of "all sets" can be organized as a category of sets and functions in a well-behaved way, inside a set theory that avoids the usual size restrictions. The authors build an extended version of a set theory called New Foundations with urelements, and show that the category of certain coded set-functions in it behaves like the standard category of sets. The text also says the construction has been formalized in the Lean proof assistant and that the consistency argument uses a proof method called a signed tableau.
- **Why it matters**: It bears on a long-standing question of how to treat very large collections (such as the collection of all sets) in a principled way, and on whether category-theoretic axiomatizations of sets can coexist with set theories that allow such collections. The text does not establish wider implications, and the reach of the result beyond this specific construction is not stated.
- **Background needed**: - Set theory: collections of objects; ZFC is the standard axiom system, and its consistency is assumed as a starting point here.
- New Foundations (NF): a set theory that allows a universal set and avoids some paradoxes via a restriction on comprehension.
- Urelements: objects that are not sets but can belong to sets.
- Category theory: objects and arrows (functions) between them; an elementary topos is a category that behaves like the category of sets.
- ETCS: Lawvere's axioms characterizing the category of sets and functions; "with Choice" adds the axiom of choice.
- Consistency relative to ZFC: if ZFC is free of contradiction, so is the new theory.
- Lean: a computer proof assistant used to check the construction mechanically. · level: research-level

<details><summary>Original abstract</summary>

Relative to the consistency of Zermelo-Fraenkel set theory with Choice (ZFC), we construct an expansion of New Foundations with urelements (NFU) whose category of coded set-functions is a model of Lawvere's Elementary Theory of the Category of Sets (ETCS) with Choice. Every ambient set of sets is an object of this category, including the set of all ambient sets. In every model of the expansion axioms the coded category is a nondegenerate elementary topos, and for each object there is an object admitting no monomorphism into it. The category satisfies ETCS with Choice whenever ambient splitting Choice holds. In the constructed model this principle follows from Choice in the source ZFC model. The same expansion witnesses consistency of the extended NFU theory in a finite signed-tableau calculus. We give the construction formalized in Lean and document its verification.

</details>

### [Algebraic Model Building and Approximated Strong Completeness in Continuous Propositional Logic](https://arxiv.org/abs/2612.11834)
*Purbita Jana, Prateek* · `math.LO` · arXiv:2612.11834v1 · relevance 0.11

- **In one sentence**: The paper gives an algebraic construction of an explicit model (a truth assignment into [0,1]) for any maximally consistent theory in Continuous Propositional Logic, yielding a constructive route to its approximated strong completeness theorem.
- **In plain words**: Continuous Propositional Logic is a version of ordinary logic where statements can be "partly true," with truth measured by a number between 0 and 1. For this logic, a known result says that if a set of statements is consistent, a model exists, but the existing proof does not say what that model looks like. This paper builds the model explicitly, using a sequence of formulas that imitates the binary digits of a number between 0 and 1, and checks that it satisfies the whole set.
- **Why it matters**: In classical logic, the model for a maximal consistent set of statements can be described simply by which statements it contains, so an explicit model is a natural thing to want here. The text does not discuss applications beyond logic, so its wider relevance is unclear from this summary alone.
- **Background needed**: - Propositional logic: statements built from variables and connectives such as "and", "or", "not".
- Semantics versus proof: a semantics assigns truth values; a proof system derives statements from axioms. Completeness says the two agree.
- Strong completeness: every consequence of a set of premises is provable from it.
- Approximated strong completeness: provability holds only up to any small margin 2^(-n), for every n.
- Truth values in [0,1]: the logic allows degrees of truth, not just true or false.
- Binary expansion: writing a number between 0 and 1 as a sum of halves, quarters, eighths and so on.
- Maximally consistent theory: a set of statements that cannot be extended without contradiction. · level: research-level

<details><summary>Original abstract</summary>

Continuous Propositional Logic (CPL) does not enjoy strong completeness with respect to its standard $[0,1]$-valued semantics; instead it satisfies an approximated strong completeness theorem: $\Gamma\vDash\varphi$ if and only if $\Gamma\vdash\varphi$ $\dotminus$ $2^{-n}$ for every $n\in\mathbb{N}$. The known proof of this result guarantees the existence of a model of any arbitrary consistent set of formulae, without explicitly describing it. This approach contrasts with the classical setting, where the model for a maximally consistent theory admits a simple description in terms of the membership in the theory. Thus, we provide an algebraic approach to the approximated strong completeness theorem, and construct a model for any arbitrary maximally consistent theory in CPL. To this end, we introduce \emph{resolution sequence}, a sequence of formulae which mimics the binary expansion of a real number $r\in [0,1]$. Using resolution sequence, we assign a real number in $[0,1]$ to each formula and show that the assignment is indeed a well-defined evaluation satisfying the given theory.

</details>

## Mathematical physics

### [Solving Heun's Equation Through a Non-Linear Integral Equation](https://arxiv.org/abs/2612.11899)
*Jonah Baerman, Guido Bonori, Giovanni Ravazzini et al.* · `math-ph` · arXiv:2612.11899v1 · relevance 0.11

- **In one sentence**: The paper builds Floquet-type series solutions to the Heun and Confluent Heun equations, expresses their coefficients via a non-linear integral equation, and uses this to give integral formulas for the accessory parameter and semiclassical conformal blocks, checked numerically for small cross-ratio t.
- **In plain words**: The paper studies a family of second-order differential equations (Heun's equation and a confluent version) that appear in physics and mathematics. The authors write the solutions as series whose coefficients are determined by a solution to a non-linear integral equation. This gives an explicit way to compute a key parameter, the accessory parameter, from a related quantity called the monodromy parameter.
- **Why it matters**: The results give integral formulas that the authors say were previously predicted by links between gauge theory (instanton partition functions) and conformal field theory, and the paper aims to prove them directly. The text reports numerical agreement only for small values of the cross-ratio t, so the scope of the agreement is limited to that regime.
- **Background needed**: - Heun's equation: a second-order linear differential equation with four singular points, generalising the hypergeometric equation.
- Confluent Heun equation: a limiting form in which some singular points merge.
- Floquet solution: a solution of the form of a power series multiplied by a power of the variable, adapted to periodicity or monodromy.
- Accessory parameter: an extra constant in Heun's equation that is not fixed by the singularities and is hard to compute.
- Monodromy: how solutions change when the variable is taken around a singular point.
- Riemann-Hilbert problem: finding a function with prescribed monodromy data.
- Non-linear integral equation: an equation where the unknown function appears inside an integral in a nonlinear way.
- Conformal blocks and instanton partition functions: objects from conformal field theory and supersymmetric gauge theory, linked by known correspondences. · level: research-level

<details><summary>Original abstract</summary>

We construct Floquet solutions to the Heun and Confluent Heun equations. The coefficients of the Floquet series are represented in terms of the solution to a non-linear integral equation (NLIE). The solution to the NLIE also allows us to represent the accessory parameter as a function of a monodromy parameter, furnishing an analytic solution to a variant of the Riemann-Hilbert problem. Applications include direct proofs of integral representations of the semiclassical conformal blocks associated with the Heun and Confluent Heun equations predicted by the known relations between instanton partition functions and conformal blocks. We implement our results numerically, finding good agreement of the integral expression for the accessory parameter with the predictions from gauge theory and conformal field theory when the cross-ratio $t$ is small.

</details>

### [A quick guide to Bootstrap Positivity before the age of SDP-algorithms](https://arxiv.org/abs/2612.13034)
*Carlos R. Handy* · `math-ph` · arXiv:2612.13034v1 · relevance 0.10

- **In one sentence**: This abbreviated review argues that the Eigenvalue Moment Method (EMM), an early moment-based bootstrap approach using linear-programming-style algorithms, is the same as modern Bootstrap Positivity except for not using semidefinite programming solvers, and compares its effectiveness on Schrödinger quantum mechanics against recent bootstrap work.
- **In plain words**: This paper is a short review about a computational method for finding the energy levels of quantum systems by checking which mathematical conditions a set of averaged quantities must satisfy. The author argues that a 1985–1988 method by Handy and colleagues did the same job as today's "bootstrap positivity" approach, just with older optimization tools instead of semidefinite programming. The paper also criticizes a 2025 paper by Kahn and Rathod for how it describes earlier non-Hermitian work by Handy.
- **Why it matters**: It matters mainly to researchers in bootstrap methods and quantum mechanics who care about attribution and which numerical tools are needed. The text gives only the author's claims; it does not show new computed results, so its broader significance is unclear from this text alone.
- **Background needed**: - Bootstrap methods: finding solution limits by imposing consistency conditions, rather than solving equations directly.
- Moment problem: asking whether a list of averages (moments) could come from a genuine nonnegative probability-like distribution.
- Positivity constraints: requirements that certain matrices or quantities be nonnegative, which define a convex feasible region.
- Semidefinite programming (SDP): a family of optimization algorithms used to test whether such constraints can be met.
- Linear programming, outer approximation and cutting planes: older optimization techniques the paper says can do the same feasibility checks.
- Schrödinger equation and energy levels: the basic equation of quantum mechanics whose discrete energy values are the target.
- Non-Hermitian systems: quantum models that do not follow the usual symmetry rules, and are treated as a special case in the cited work. · level: research-level

<details><summary>Original abstract</summary>

Bootstrap Positivity (BP) has emerged as a promising computational paradigm for solving problems in conformal field theory, matrix quantum mechanics, and conventional quantum mechanics. This was stimulated by the brilliant appreciation by Lin, Han et al., and others that certain physical systems admit a moment equation formulation for the underlying positive/nonnegative configurations. These in turn can be solved for discrete state energies through Moment Problem positivity constraints, yielding converging lower and upper bounds. This perspective was stimulated by the advent of Semi-Definite Programming Algorithms (SDPA), beginning in 1995. Modern BP practitioners make use of SDPA to ascertain the feasibility (i.e., existence or nonexistence) of the underlying convex solution set. However, this approach is unnecessary; alternative methods like Outer Approximation and Cutting Plane Methods, developed decades earlier within Linear Programming, can be used. Indeed, this approach was used in the first Positive Bootstrap formulation prior to SDPA. Called the Eigenvalue Moment Method (EMM), it was introduced a decade earlier by Handy and Bessis (Phys. Rev. Lett. 55, 931 (1985)) and Handy et al. (Phys. Rev. Lett. 60, 253 (1988); Phys. Rev. A 37, 4557 (1988)). The EMM formalism is identical to BP except for its use of non-SDPA algorithms. In this abbreviated review, we comment on EMM's effectiveness when applied to Schrodinger representations of quantum mechanics, compared to BP formulations by Berenstein and Hulsey (Phys. Rev. E 107, L-053301 (2023)), etc., as well as the work by Kahn and Rathod (Phys. Rev. D 111, 105005 (2025)), who misrepresent earlier works applying EMM to non-Hermitian systems by Handy (J. Phys. A: Math. Gen 34, L271 (2001)) and Handy and Wang (J. Phys. A: Math. Gen 36, 11513 (2003)).

</details>

## Optimization and control

### [Adaptive Sampling Gradient Tracking Algorithms for Decentralized Stochastic Optimization](https://arxiv.org/abs/2612.12396)
*Albert S. Berahas, Raghu Bollapragada, Wei Wang* · `math.OC` · arXiv:2612.12396v1 · relevance 0.14

- **In one sentence**: A stochastic randomized gradient tracking framework for decentralized strongly convex optimization that uses randomized communication and adaptive sampling conditions based on gradient tracking vectors, with claimed linear convergence in expectation.
- **In plain words**: Many computers each hold only their own private data and must jointly find the best overall answer by talking only to nearby machines. This paper proposes a method where the machines sometimes skip communication at random and adjust how many data samples they use at each step, based on a running estimate they keep. The authors report that, for well-behaved (strongly convex) problems, the method reaches the solution at a steady rate in expectation, with the cost of computation and communication scaling as stated in their complexity claims.
- **Why it matters**: Decentralized learning, where data stays on local devices, is an active area, and the paper targets the trade-off between computation and communication that practitioners care about. The text does not show how the complexity results compare with the wider literature beyond the claim of matching deterministic rates, so its practical weight is best judged after reading the full proofs and experiments.
- **Background needed**: - Decentralized optimization: a network of nodes, each with a private objective, collectively minimizing the sum of them using only neighbor-to-neighbor messages.
- Stochastic gradient: a noisy estimate of the slope of a function, computed from random data samples rather than all the data.
- Gradient tracking: a technique where each node keeps a running estimate of the global gradient so that local steps head toward the common solution.
- Strong convexity: a smoothness-and-bowl-shape condition on the objective that guarantees a unique minimum and fast convergence.
- Linear convergence: the error shrinks by a fixed fraction each iteration, so reaching accuracy ε takes about log(1/ε) steps.
- Computational complexity O(1/ε): number of gradient evaluations needed grows like one over the target accuracy.
- Expected communication complexity: the average number of communication rounds needed, here stated as O(log(1/ε)). · level: research-level

<details><summary>Original abstract</summary>

In decentralized stochastic optimization over networks, each node has access only to a local stochastic objective function, and the nodes collectively minimize the global objective through local computations and information exchange (communication) with their neighbors. Specifically, we consider problems in which the local objective functions are expectations of stochastic functions. Gradient tracking methods have emerged as a popular class of algorithms for solving decentralized optimization problems due to their strong theoretical guarantees and robust empirical performance. While their efficiency depends critically on balancing the costs of computation and communication, existing stochastic gradient tracking methods typically offer limited flexibility in managing this trade-off and either converge only to a neighborhood of the solution or converge to the solution at a slower rate than their deterministic counterparts. In this work, we propose a stochastic randomized gradient tracking framework that introduces flexibility through randomized communication and incorporates novel adaptive sampling conditions based on gradient tracking vectors to control the accuracy of local stochastic gradient estimates. For strongly convex objectives, we establish linear convergence in expectation to the solution. Furthermore, we show that the proposed framework achieves an optimal computational complexity of $O(1/\varepsilon)$ in terms of stochastic gradient evaluations and an optimal expected communication complexity of $O(\log(1/\varepsilon))$ for obtaining an $\varepsilon$-accurate solution. Finally, numerical experiments on quadratic and binary classification logistic regression problems demonstrate the efficiency and effectiveness of the proposed framework.

</details>

### [Stochastic Linear--Quadratic Control with Interval Constraints](https://arxiv.org/abs/2612.12381)
*Linyu Miao, Lihua Bai* · `math.OC` · arXiv:2612.12381v1 · relevance 0.14

- **In one sentence**: Solves a one-dimensional stochastic linear-quadratic control problem whose control is confined to a time-dependent interval, using regularity and free-boundary analysis in place of Riccati equations, with threshold curves that split the state-time domain into three regions.
- **In plain words**: The paper studies how to steer a randomly evolving system toward a low-cost outcome when the steering input can only take values inside a allowed range that changes over time. Standard textbook methods rely on a neat quadratic formula, and the authors note that such a range generally breaks that formula, so they use a more direct analysis instead. They show the best control changes smoothly between the limits in the middle region, sits at a limit outside it, and is bang-bang (always at an extreme) in one explicitly solved special case.
- **Why it matters**: Constraints on control inputs are common in engineering and finance, and this work shows that the usual closed-form solution method fails for interval constraints and offers a replacement analysis. The text does not indicate applications or wider impact beyond the theory and numerical examples, so its reach beyond this class of problems is unclear.
- **Background needed**: - Optimal control: choosing an input over time to minimize a cost, here a quadratic (squared-error-type) cost.
- Stochastic system: the state is driven by random noise, modeled as a diffusion (a random-walk-like process).
- Value function: the best achievable cost starting from each state and time.
- Riccati equation: the standard tool that gives a clean solution for unconstrained linear-quadratic problems; it no longer applies once the control is bounded.
- Free boundary: an unknown curve separating regions where the optimal policy takes different forms.
- Bang-bang control: an optimal input that always sits at one of its extreme allowed values.
- Degenerate equation: a governing equation whose diffusion term vanishes in some region, which requires special regularity arguments. · level: research-level

<details><summary>Original abstract</summary>

This paper studies a one-dimensional stochastic linear--quadratic (LQ) optimal control problem in which the scalar control is constrained to a time-dependent interval. In contrast to the classical unconstrained and cone-constrained cases, bounded interval constraints generally destroy the quadratic structure of the value function, rendering standard Riccati-based methods inapplicable. To overcome this difficulty, we develop a direct analytical approach combining regularity analysis of the associated degenerate equations with free-boundary analysis. For control-dependent diffusion, we establish the regularity of the value function even when the control interval contains a diffusion-cancelling control, and determine the corresponding degenerate curve explicitly. We then prove the existence of two continuous, nonintersecting threshold curves that partition the state--time domain into three regions. Between these curves, the unique optimal feedback control varies continuously and strictly monotonically between the control bounds; outside, it equals the corresponding endpoint. When the diffusion is uncontrolled and uniformly nondegenerate, we derive an explicit threshold curve and prove that bang--bang control is optimal. Finally, numerical examples show that relaxing the model assumptions can produce more complex and varied threshold configurations.

</details>

## Statistics theory

### [Finite-particle bias correction for entropy-regularised mean-field optimisation](https://arxiv.org/abs/2612.13331)
*Louis Sharrock, Yann McLatchie, David T. Frazier et al.* · `stat.ML` · arXiv:2612.13331v1 · relevance 0.12

- **In one sentence**: The paper derives the leading term of the finite-particle bias in approximating entropy-regularised mean-field optimisers and proposes two implementable corrections that provably remove that leading-order bias.
- **In plain words**: Some statistical and machine-learning methods need to find a best-fit probability distribution, but the answer is only defined implicitly, so it cannot be computed directly. A common workaround is to use a finite set of sample points (particles) as a stand-in, which works but leaves a systematic error that depends on how many points are used. This paper works out the main part of that error and uses it to build two correction methods that, according to the authors, remove that main part.
- **Why it matters**: Mean-field neural networks and predictively oriented uncertainty quantification are named as motivating uses, so more accurate finite-particle approximations could matter there. The text does not report numerical experiments or comparisons, so the practical size of the gain is not established from the excerpt alone.
- **Background needed**: - Mean-field optimisation: minimising a functional over probability distributions, often for very large systems of interacting components.
- Entropy regularisation: adding a penalty based on entropy (a measure of spread or randomness) so the minimiser is smoother and well defined.
- Fixed-point equation: the minimiser is characterised as a solution to an equation it must satisfy, rather than as an explicit formula.
- Finite-particle approximation: replacing a continuous distribution with a finite collection of sample points, which introduces bias that shrinks as the number of points grows.
- Bias expansion: writing the error as a series in powers of 1/N (N the number of particles), so the leading term can be identified and subtracted. · level: research-level

<details><summary>Original abstract</summary>

Entropy-regularised mean-field optimisation problems arise across computational statistics and machine learning, including in predictively oriented uncertainty quantification and the training of mean-field neural networks. Unfortunately, solving such problems is challenging: the minimiser is generally only characterised implicitly via a fixed-point equation, rather than through an unnormalised density that can be evaluated pointwise. To overcome this challenge, one approach is to construct a suitable finite-particle approximation to the minimiser. Whilst computationally convenient, this approach introduces a systematic bias for any finite number of particles. In this paper, we explicitly characterise the leading term in this bias, and use the resulting expansion to construct two implementable bias corrections. Both provably eliminate the leading-order bias, thus yielding more accurate approximations to the mean-field minimiser.

</details>

### [Whole-space approximation and regression with ReLU networks](https://arxiv.org/abs/2612.13351)
*Hien Duy Nguyen, Jacob Westerhout, TrungTin Nguyen et al.* · `math.ST` · arXiv:2612.13351v1 · relevance 0.11

- **In one sentence**: The paper proves approximation rates for functions on all of R^d using ReLU networks built from location-scale tent kernels, and derives an adaptive ReLU least-squares regression estimator with near-minimax prediction error under stated design conditions.
- **In plain words**: The paper studies how well simple neural networks with ReLU (a basic "switch-on-if-positive" unit) can imitate smooth functions over the whole of d-dimensional space, not just a bounded box. It also uses these networks to fit a curve to noisy data from random inputs. The authors report explicit error rates for approximation, and for regression they report an error that is close to the best achievable, up to a logarithmic factor.
- **Why it matters**: Most approximation results assume inputs lie in a bounded region, so extending the guarantees to all of R^d matters for unbounded input distributions. The work connects neural network approximation theory with classical nonparametric regression and minimax rates; its practical impact beyond that is not addressed in the text.
- **Background needed**: - ReLU network: a function built from layers of units that output max(0, x).
- Hidden units: the internal units whose count N measures network size.
- Sobolev space W^{s,p}: functions with bounded smoothness of order s measured in L^p.
- Approximation rate N^{-s/(2s+d)}: error shrinking as network size grows, slower when dimension d is large.
- Tent function kernel: a bump shape (a triangle-like function) shifted and scaled, used as a building block.
- Least squares regression: fitting a function by minimising squared errors on data.
- Minimax rate: the best worst-case error any estimator can achieve; "near-minimax" means close to it up to a log factor.
- Design density: the probability distribution generating the inputs. · level: research-level

<details><summary>Original abstract</summary>

We study approximation and least squares regression on $\mathbb R^d$ via rectified linear unit (ReLU) networks. For functions with bounded $\mathcal W^{s,p}(\mathbb R^d)$ and $\mathcal L^1(\mathbb R^d)$ norms, where $0<s\le1$ and $1<p<\infty$, we obtain explicit approximation rates using linear combinations of location-scale tent function kernels constructed from ReLUs. In particular, for $p=2$, these constructions are realised by networks with two hidden layers whose $\mathcal L^2(\mathbb R^d)$ approximation error is of order $N^{-s/(2s+d)}$ in the number of hidden units $N$. The rate is sharp over the location-scale family of tent function kernels, whereas a common compact support permits the faster rate of $N^{-s/d}$. Using the same kernels, we propose an adaptive ReLU regression estimator for bounded Sobolev targets and fully supported designs with locally regular log-density and exponential tails. The estimator has expected squared prediction error that is of near-minimax order $n^{-2s/(2s+d)}$ up to a logarithmic factor in sample size $n$. When the design density is known, we can also construct an oracle estimator that attains this minimax rate without the logarithm under an additional integrated second-moment condition. These estimators are realisable as ReLU networks with fixed depth and $O(n)$ hidden units.

</details>

## Statistical methods and applications

### [Model based clustering of incomplete functional data](https://arxiv.org/abs/2612.12014)
*Cristina Anton, Valeria Cardona Vel\'asquez, Mariana Sandoval Garz\'on* · `stat.ME` · arXiv:2612.12014v1 · relevance 0.14

- **In one sentence**: The paper extends the funHDDC model-based clustering method for functional data to handle values missing at random, using an EM algorithm that imputes missing values and estimates parameters jointly.
- **In plain words**: Many measurements collected over time, such as curves from sensors or gene activity over a series of time points, have gaps where some readings are absent. This paper describes a way to sort such curves into groups even when some readings are missing. The authors fill in the gaps and fit the grouping model at the same time, and they test the approach on simulated data, gene expression data, and Canadian weather data.
- **Why it matters**: Missing readings are common in real datasets, and methods that can group incomplete curves without discarding or crudely patching them are useful in many fields. The text does not report how the method compares with existing alternatives, so its practical advantage is not established here.
- **Background needed**: - Functional data: each observation is a curve (a function over time or another continuum), not a single number.
- Clustering: sorting observations into groups with similar patterns, without labels given in advance.
- Model-based clustering: assuming the data come from a mixture of probability distributions, one per group, and fitting that model.
- Missing at random: the chance that a value is missing does not depend on the value itself.
- Imputation: estimating plausible values to replace the missing ones.
- Maximum likelihood and EM algorithm: a standard way to fit such models by repeatedly estimating missing pieces and then updating parameters until they settle. · level: research-level

<details><summary>Original abstract</summary>

Missing values occur in many real-world functional data. Here, we extend the funHDDC clustering method to accommodate data sets with values missing at random. We define a family of latent mixture models and perform imputation and maximum-likelihood estimation simultaneously. We develop an Expectation Maximization algorithm for parameter estimation. We illustrate the performance of the proposed method for simulated data, gene expression data, and Canadian weather data.

</details>

### [Component-specific variable selection in restaurant survival analysis using a penalized finite mixture of accelerated failure-time models](https://arxiv.org/abs/2612.12798)
*Junho Ahn, Byungji Choi, Sangkon Oh* · `stat.AP` · arXiv:2612.12798v1 · relevance 0.11

- **In one sentence**: A penalized finite mixture of accelerated failure-time models with SCAD-based, component-specific variable selection is applied to right-censored restaurant operating durations in Busan, South Korea (5,773 restaurants opened 2021–2022, followed to June 30, 2025).
- **In plain words**: This study looks at how long newly opened restaurants in Busan, South Korea stay in business, and what goes with longer or shorter survival. The researchers linked administrative business records with neighborhood information for 5,773 restaurants and allowed different groups of restaurants to follow different patterns. They found that business size is linked to longer operation in two groups, more strongly in one, and that some neighborhood factors matter only for the group with the most closures.
- **Why it matters**: Restaurant closures matter for small-business policy and for the health of local commercial areas. The paper's main point is methodological: a single common model can hide differences between groups of businesses, which may matter for how policy is targeted, though the text does not show how the findings would be used in practice.
- **Background needed**: - Survival analysis: studies time until an event (here, a restaurant closing).
- Right-censored data: some restaurants were still open at the end of follow-up, so their full duration is unknown; they are counted only up to that point.
- Accelerated failure-time model: a regression that relates covariates to how quickly or slowly the event happens, by stretching or shrinking time.
- Cox regression: the common standard model for survival data, used here as a comparison.
- Finite mixture model: assumes the data come from several hidden subgroups (components), each with its own regression pattern.
- Penalized variable selection (SCAD): a statistical penalty that drives weak or irrelevant predictors to zero, so only the relevant ones are kept in each subgroup.
- Nested active sets: the variables selected in one subgroup are a subset of those selected in another. · level: research-level

<details><summary>Original abstract</summary>

Understanding the factors associated with the early-stage survival of restaurants is important for small-business sustainability and the management of local commercial districts. This study examines how establishment-level characteristics and neighborhood conditions are associated with restaurant operating duration in Busan, South Korea. We construct a right-censored dataset of 5,773 restaurants that opened during 2021--2022, with follow-up until June 30, 2025, by linking administrative records with neighborhood-level variables. To account for latent heterogeneity, we employ a penalized finite mixture of accelerated failure-time models that allows component-specific variable selection. The three-component model selected under the smoothly clipped absolute deviation (SCAD) penalty exhibits nested active sets across the latent components. Business size is positively associated with operating duration in two components, with a substantially stronger association in one component. Several neighborhood characteristics that are not statistically significant in the conventional Cox regression are selected in the component with the highest observed closure proportion. These findings highlight heterogeneous patterns of covariate associations with restaurant survival that may be obscured by a common regression structure.

</details>

## AI industry news

### [What You Can Build in 24 Hours with Small Language Models on a Lenovo ThinkStation PGX (NVIDIA GB10)](https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.23

- **In one sentence**: A news piece, judging only by its title, about what developers might build in 24 hours using small language models on a Lenovo ThinkStation PGX machine built around NVIDIA's GB10 chip; the body text is missing, so details are unverified.
- **In plain words**: This item appears to be about a hands-on challenge: how much a person could make in one day using smaller AI language models on a specific desktop computer from Lenovo. The text available to me is empty, so I cannot say what was actually built, how well it worked, or what conclusions were drawn.
- **Why it matters**: It may interest people following how capable AI models are running on smaller, local desktop hardware rather than large data centers, but the article's claims cannot be checked from the title alone. Its significance is unclear without the full text.
- **Background needed**: - Language model: an AI system trained on large amounts of text to read and write language.
- Small language model: a version with fewer internal settings (parameters), usually cheaper and faster to run than the largest models.
- Local or on-device AI: running the model on your own computer instead of a remote cloud service.
- NVIDIA GB10: a processor chip made by NVIDIA, the company known for graphics and AI chips; the title names it as the chip inside the machine.
- Lenovo ThinkStation PGX: a desktop workstation made by Lenovo, named in the title. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [AgentPhone raises $4.5M to give AI agents their own phone numbers](https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: A Y Combinator-backed startup, AgentPhone, has raised $4.5 million to let AI agents obtain their own phone numbers and communicate over several messaging platforms.
- **In plain words**: A small company called AgentPhone has raised $4.5 million in funding. Its product gives AI software "agents" (programs that act on a user's behalf) their own phone numbers, and lets those agents sign themselves up for numbers and send and receive messages across different messaging apps. The text is a short announcement and does not say much more about how it works.
- **Why it matters**: It points to a practical step in letting AI programs take actions on their own, such as contacting people or services by text or call. Whether this becomes widely used is unclear from the text alone.
- **Background needed**: - AI agent: a program that carries out tasks for a person, rather than only answering questions.
- Phone number as an identity: numbers are used to receive verification codes and to send and receive messages, so giving an agent one lets it interact like a person would.
- Y Combinator (YC): a well-known startup accelerator that funds early-stage companies.
- Seed-stage funding: a small early investment round, here $4.5 million.
- The article is brief and gives no details on pricing, users, security, or rules for how agents may use numbers. · level: introductory

<details><summary>Original abstract</summary>

The YC-backed startup lets AI agents sign themselves up for phone numbers and communicate across multiple messaging platforms.

</details>

### [Former product chief at X launches trust infrastructure startup called Foil](https://techcrunch.com/2026/12/09/former-product-chief-at-x-launches-trust-infrastructure-startup-called-foil/)
*Lucas Ropek* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A former product chief at X has launched Foil, a startup aiming to provide "trust infrastructure" that helps companies distinguish good bots from bad bots as AI agents spread across online activity.
- **In plain words**: A former product leader at X (the social media company formerly called Twitter) has started a new company called Foil. The company says it wants to help businesses tell apart useful automated programs, or "bots," from harmful ones, as AI agents, software that acts on a person's behalf online, become more common. The text is a short announcement and does not describe how the product works or any results.
- **Why it matters**: As AI agents take on more online tasks, companies may need better ways to verify which automated visitors are legitimate, which could matter for security and online services. The article is thin, so it is unclear how Foil would do this or whether it will succeed.
- **Background needed**: - A "bot" is an automated program that performs tasks online; some are harmless (such as search engine crawlers), others are abusive (such as spam or fraud).
- An "AI agent" is an AI system that carries out multi-step tasks for a user, such as booking, browsing, or buying.
- "Trust infrastructure" refers to the underlying tools and systems that let parties verify who or what they are dealing with online.
- The article gives no details on Foil's technology, funding, team, or customers. · level: introductory

<details><summary>Original abstract</summary>

A new startup seeks to help companies tell the difference between good bots and bad bots, as agents increasingly become integrated into the flow of digital life.

</details>

### [Can Your Agent's Memory Find the Answer? Introducing recall-eval](https://huggingface.co/blog/recall-eval)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.09

- **In one sentence**: A news item titled "Can Your Agent's Memory Find the Answer? Introducing recall-eval" appears to announce an evaluation tool for testing whether AI agents can retrieve the right information from their memory, but the article text is unavailable, so its details cannot be confirmed.
- **In plain words**: The title suggests a new tool called recall-eval, aimed at checking whether AI agents, the programs that carry out multi-step tasks for people, can find the right stored information when they need it. The article body is missing, so I cannot say how the tool works, what it was tested on, or what it found.
- **Why it matters**: Agents that remember past conversations or documents are becoming more common, so a way to test whether their memory actually works could matter to developers. Beyond the title, I cannot say how significant this release is.
- **Background needed**: - AI agent: a software system that takes actions over several steps, such as searching, writing, or booking, rather than only answering one question.
- Memory in an agent: stored notes or past information the agent can look up later, often kept in a database and searched when needed.
- Evaluation ("eval"): a standard test or benchmark used to measure how well a system performs a task.
- Recall: in this context, whether the system successfully retrieves the right stored information when asked. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [Agents That Wake Up: How CUGA Listens, Acts and Reports Back](https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.08

- **In one sentence**: A news piece titled "Agents That Wake Up: How CUGA Listens, Acts and Reports Back" that appears to introduce CUGA, an AI agent system, but the article body is missing, so its claims cannot be verified.
- **In plain words**: The item is about CUGA, a system described by its title as one that listens, acts, and reports back, which suggests an AI program that can take tasks and carry them out on its own. The text available to me is empty, so I cannot say what CUGA does in detail, how well it works, or what was tested.
- **Why it matters**: AI agents, programs that carry out multi-step tasks rather than just answering questions, are a growing area of interest, so a new system in that space may be relevant. Beyond the title, though, I cannot tell what is new about CUGA or how it compares to other tools.
- **Background needed**: - An "AI agent" is software that takes a goal, makes a plan, and uses tools or other programs to complete it, rather than only replying to a single prompt.
- "Listens, acts and reports back" in the title describes a general pattern: receive a request, perform steps, and give a result.
- The article body is missing, so any details about CUGA's design, performance, or availability are unknown.
- For a fuller picture, look for the original article or the project's own documentation. · level: introductory

<details><summary>Original abstract</summary>



</details>

## Model architectures and training

### [Beyond the Calibration Window: Memory-Length-Aware State Pruning for Linear Attention](https://arxiv.org/abs/2612.12939)
*Sangheon Lee, Hyuk-Jae Lee* · `cs.LG` · arXiv:2612.12939v1 · relevance 0.33

- **In one sentence**: The paper shows that Fisher-based importance estimates computed over a short calibration window underweight attention heads with long memory, and proposes Corrected Fisher, a training-free pruning method that adjusts for this bias when allocating per-head state capacity in linear attention models.
- **In plain words**: Language models that process text with "linear attention" keep a compact running memory, and that memory can be trimmed to save compute and speed up generation. This paper looks at how to decide how much memory each internal component (head) keeps when trimming. It finds that a standard scoring method, run on a short sample of text, underrates components that remember things over longer spans, which mainly hurts tasks that require recalling specific details.
- **Why it matters**: Trimming the memory of these models can make long-context decoding cheaper, and the text reports a 2.03x end-to-end decoding speedup at a 30% keep ratio on an A100 GPU at batch size 256. The bias matters most for retrieval, which perplexity and simple zero-shot tests largely miss, so evaluating only those could hide the problem. How broadly the correction transfers beyond the tested models (Gated DeltaNet 1.3B, Qwen3.5-2B) and to quantization is not established by the text alone.</why>
<parameter name="background">- Linear attention: a variant of the attention mechanism that compresses past context into a fixed-size recurrent state instead of storing every token.
- Heads: parallel sub-components of an attention layer, each with its own state.
- Pruning: removing parts of a model (here, channels of the state) to reduce memory and compute.
- Fisher importance: a score estimating how much each part of a model affects its outputs, computed from gradients on sample data.
- Calibration window: the length of sample text used to compute these scores.
- Retrieval: the model's ability to recall a specific fact from earlier in its input.
- Keep ratio: the fraction of state channels retained after pruning.
- Recovery fine-tuning: brief retraining after pruning to recover lost quality; Corrected Fisher does not need it.</background>
<parameter name="difficulty">research-level
- Matched keywords: attention, linear attention, quantization

<details><summary>Original abstract</summary>

In linear attention, pruning channels from recurrent states reduces memory and decoding costs, but uniform pruning can severely degrade retrieval performance. We show that per-head capacity allocation substantially affects pruning quality and identify a limitation of Fisher importance estimates for the allocation: when measured within a finite calibration window, they underestimate the relative importance of heads whose memory lengths are long compared with the window. This calibration-window bias appears in retrieval performance but is largely hidden in perplexity and zero-shot accuracy. We propose Corrected Fisher, a training-free state pruning method that corrects this bias using per-head memory lengths and the calibration-window length. A truncation model estimates the fraction of temporal contributions observed within the window, allowing importance to be corrected across heads while preserving intra-head channel rankings. On Gated DeltaNet 1.3B, Corrected Fisher uses only 2K-token calibration to achieve retrieval performance comparable to Fisher-based pruning with a 32K-token window and outperforms DRRQR with recovery fine-tuning on retrieval. At a 30% keep ratio, our method achieves a 2.03$\times$ end-to-end decoding speedup over the dense model on an A100 GPU at a batch size of 256. The correction also improves retrieval performance on the hybrid model Qwen3.5-2B, and an adapted correction reduces a similar calibration-window bias in recurrent-state quantization.

</details>

### [Poisson-Kernel Attention Initialization for Sparse MoE Pretraining](https://arxiv.org/abs/2612.12933)
*Jiang Wu, Yutong Song, Hongbo Wang et al.* · `cs.LG` · arXiv:2612.12933v1 · relevance 0.30

- **In one sentence**: A hyperparameter-free, Poisson-kernel-inspired attention initialization that spreads rotary query-key biases across heads and rescales output projections, reported to speed up pretraining of a 5B sparse Mixture-of-Experts model and keep shallow experts learning.
- **In plain words**: Large language models are often built from many specialist sub-networks ("experts"), but only a few are switched on for each word. In this paper, the authors report that in the early layers of such models, these experts can stop learning and shrink during training. They propose a simple way to set up the attention layers at the start of training so that every layer looks at context over a different range, from nearby words to the whole passage.
- **Why it matters**: The reported result is that the new starting setup reaches the same validation loss with 18% to 39% fewer training tokens than the baselines tested, which would matter for training cost if it holds up. The text does not show whether the gain carries over to other model sizes or training setups, so this is a claim about one 5B model.
- **Background needed**: - Mixture-of-Experts (MoE): a model design where a router sends each token to a small subset of expert sub-networks, saving compute.
- Pretraining and validation loss: the early large-scale training phase, measured by how well the model predicts held-out text; lower is better.
- Attention: the mechanism that lets each word weigh other words in the input when building its representation.
- Rotary position embedding (RoPE): a way of encoding word order by rotating query and key vectors at different frequencies.
- Query-key bias: an adjustable offset added to attention scores; here it is set at initialization rather than learned from scratch.
- Poisson kernel: a mathematical smoothing function, used here as a template for how far back each head looks.
- AdamW: a standard optimizer for training neural networks.
- Saddle point with zero gradient: a flat spot where the training signal is too weak to move the parameters. · level: research-level
- Matched keywords: attention, pretraining, architecture

<details><summary>Original abstract</summary>

Sparse Mixture-of-Experts (MoE) architectures substantially improve language model scaling, but routed experts in shallow layers are observed to stop updating and shrink early in pretraining as expert sparsity grows under AdamW. We address this issue with a simple, hyperparameter-free multi-scale attention initialization based on the Poisson kernel. Given standard rotary attention, our method initializes rotary query-key biases via RoPE's frequency hierarchy into local-to-global lookback windows across heads, and rescales each head's output projection to match the initial variance of uniform attention. On a 5B-parameter MoE activating 8 of 512 routed experts per token, our initialization reaches the 20k-step validation loss of standard, local-convolution, and auxiliary-loss baselines using 39%, 26%, and 18% fewer tokens, respectively. It also activates attention across all layers and keeps shallow experts actively learning without altering the model architecture or training objective. This approach is motivated by our finding that in bias-free rotary attention, purely positional scoring starts at a zero-gradient saddle point that deeper layers escape first. Once deeper layers monopolize local context, earlier attention layers stay idle and pass only single-token inputs to shallow experts, starving them of learnable signal.

</details>

## Machine learning theory

### [SURE-CP: Support-Driven Calibration Sharing for Grouped Conformal Prediction with Extremely Data-Scarce Classes](https://arxiv.org/abs/2612.12149)
*Ganlin Feng, Jasper Zhongyuan Zhang, Yuxi Long et al.* · `cs.LG` · arXiv:2612.12149v1 · relevance 0.32

- **In one sentence**: SURE-CP learns which classes should share calibration data from a separate support set, then pools calibration scores within those groups to set class-specific conformal thresholds when each class has very few calibration examples.
- **In plain words**: Machine learning models often output a set of possible answers instead of a single guess, and that set should contain the right answer a stated fraction of the time. When a task has many categories and only a handful of labelled examples per category, the reliability estimate for each category becomes unstable. This paper proposes grouping similar categories so they share their calibration examples, and reports that this reduces the number of categories that are covered too rarely.
- **Why it matters**: Reliable uncertainty sets matter when data is scarce, such as rare classes in medical or safety settings. The text reports reductions in under-covered classes against standard and clustered baselines on six benchmarks, but it does not say how general these gains are beyond those benchmarks, so their wider significance is unclear.
- **Background needed**: - Classification: a model assigns inputs to one of several labelled categories.
- Conformal prediction: a wrapper that turns a model's scores into prediction sets with a guaranteed average coverage, assuming the data are exchangeable (order does not matter).
- Calibration set: held-out labelled examples used to choose the threshold that sets how big each prediction set is.
- Class-conditional (per-class) coverage: whether the sets hit the true label at the target rate for each category, not just on average.
- Under-coverage: a category whose prediction sets miss the true label more often than the target allows.
- Support set: a separate labelled set used here only to learn which classes should be grouped.
- Balanced benchmarks: test datasets where each class has equal numbers of examples. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Conformal prediction provides finite-sample prediction sets with marginal coverage guarantees under exchangeability. In many-class classification with only a few calibration examples per class, class-specific thresholds are unstable, whereas a global threshold ignores heterogeneous class difficulty. We propose SURE-CP, a support-driven framework for grouped conformal prediction under extreme data scarcity. SURE-CP learns a calibration-sharing structure from a separate support set, then pools calibration scores within the resulting groups to estimate group-specific thresholds while preserving the split-conformal procedure. Experiments across six balanced many-class benchmarks and three conformal scores show improved empirical class-level reliability. Across the six benchmarks, SURE-CP reduces the fraction of under-covered classes by 16.5% over Standard CP and 6.6% over Clustered CP, and reduces the mean undercoverage gap by 26.5% and 12.4%, respectively, while maintaining competitive coverage-efficiency trade-offs. These results support support-driven calibration sharing as an effective strategy for conformal prediction with extremely scarce calibration data.

</details>

### [Central Limit Theorem and Gaussian Fluctuations for Mean-Field Transformer Dynamics](https://arxiv.org/abs/2612.11871)
*Andrej Srakar* · `math.PR` · arXiv:2612.11871v1 · relevance 0.28

- **In one sentence**: The paper proves a functional central limit theorem for Gaussian fluctuations around the mean-field limit of self-attention dynamics viewed as an interacting particle system on the unit sphere, with the exponential attention kernel, including a stability estimate in negative Sobolev spaces and a characterization of the limit as a linear nonlocal transport equation.
- **In plain words**: The paper studies transformer-style attention, where each token's representation is updated based on how strongly it relates to the others, and treats the many tokens as a crowd of interacting particles. When the number of particles is large, the crowd behaves like a smooth average flow, and the paper asks how far a finite system strays from that average. It shows that the random leftover wobble, which comes only from the randomly drawn starting embeddings, settles into a predictable Gaussian (bell-curve) pattern.
- **Why it matters**: Understanding how finite-size transformer dynamics deviate from their infinite-size limit is a basic theoretical question about why attention models behave as they do. The text positions the result against neural tangent kernel limits for random finite-width networks, but it does not show any practical consequences, so its connection to real models is unverified.
- **Background needed**: - Self-attention: a mechanism where each token's update is a weighted average of other tokens, with weights from query-key similarity, normalized by an exponential (softmax).
- Mean-field limit: the behavior of a system with infinitely many interacting particles, described by a probability distribution instead of individual particles.
- Central limit theorem: the fact that averages of many random effects approach a bell-curve (Gaussian) distribution; the functional version describes whole random paths.
- Fluctuations: the random deviations of a finite system from its mean-field limit.
- Sobolev spaces: function spaces that measure smoothness; negative Sobolev spaces hold generalized objects like empirical measures.
- Dobrushin-style stability: a Lagrangian argument bounding how much two particle systems drift apart as a function of their starting positions.
- Neural tangent kernel: a theory where very wide networks behave like fixed linear models during training; the paper contrasts its setting with this. · level: research-level
- Matched keywords: mean-field, neural tangent kernel

<details><summary>Original abstract</summary>

We study Gaussian fluctuations around the mean-field limit of self-attention dynamics obtained by interpreting token representations as an interacting particle system on the unit sphere. The finite system is deterministic conditional on its initial token embeddings; its randomness is generated by an i.i.d. initial sample. The attention weights are normalized exponentials of query-key interactions, and the value map determines the transported direction. We compute the first variation of the normalized attention velocity with respect to the underlying probability measure, which yields an explicit linear nonlocal operator governing the fluctuations. For the exponential attention kernel we prove, without any further assumption, a stability estimate in negative Sobolev spaces (by a Lagrangian argument in the spirit of Dobrushin), a quadratic bound on the Taylor remainder, tightness, and uniqueness of the limit. The limiting process is the unique centered Gaussian solution of a deterministic linear nonlocal transport equation, with covariance inherited entirely from the initial empirical measure; in particular, no additional time-white noise appears. We give a backward-propagator representation and an explicit space-time covariance formula. The result is a functional central limit theorem in a path space of negative Sobolev distributions. We finally discuss the distinction between this particle-system fluctuation theorem and neural tangent kernel limits for random, finite-width parameterizations.

</details>

## Large language models

### [W\"uNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization](https://arxiv.org/abs/2612.13565)
*Ravi Kiran Chikkala, Jemsungba Walling, Lennart Keller et al.* · `cs.CL` · arXiv:2612.13565v1 · relevance 0.17

- **In one sentence**: A shared-task submission that fine-tunes Sarvam-30B and Gemma-3-12B with LoRA adapters for direct translation across 12 Indian-language directions, using native scripts, and reports first place in the unconstrained track.
- **In plain words**: This paper is a team's entry in a competition for translating directly between Indian languages, which have far less training data than languages like English. The team tested large language models (AI systems that generate text) in two ways: asking them to translate with a few examples or none, and lightly retraining them on translation data. Their best systems, built on two open models, came out on top in the category that allows retraining.
- **Why it matters**: Machine translation for under-resourced languages matters for access to information and services in India, and the paper offers a concrete, public recipe with code. The title also points to a cost of romanization (writing languages in Latin letters), but the summary text provided does not show what that finding is, so its significance cannot be judged from this text alone.
- **Background needed**: - Machine translation: software that converts text from one language to another.
- Large language model (LLM): a large AI model trained on text that can generate and translate language.
- Decoder-only model: a type of LLM that writes text one token at a time.
- Zero-shot / few-shot prompting: asking a model to do a task with no or a few worked examples, without changing its internal settings.
- Fine-tuning and LoRA: further training a pretrained model on task data; LoRA does this by updating only a small add-on set of parameters, which is cheaper.
- Unconstrained track: a shared-task category where any pretrained model may be adapted, as opposed to a restricted category.
- Native script: writing a language in its own alphabet (e.g., Devanagari), as opposed to romanized Latin spelling.
- Shared task: a common benchmark competition where teams submit systems scored on the same test data. · level: intermediate

<details><summary>Original abstract</summary>

We present our submission to the COILD-INDIC-MT 2026 shared task, which focuses on direct translation across six pairs of Indian languages, facilitating machine translation for under-resourced Indian languages. Specifically, we participate in the unconstrained track, which permits fine-tuning of pretrained models. Within this setting, we evaluate open-source decoder-only large language models (LLMs) using zero-shot and few-shot prompting, as well as LoRA-based fine-tuning approaches. Our submitted systems are based on Sarvam-30B and Gemma-3-12B, fine-tuned jointly across 12 translation directions using native scripts. Our team, W\"uNLP, secured first place in the unconstrained track, achieving the best performance across all 12 translation directions. The code for our experiments is publicly available at https://github.com/formallinguist/Icon_2026.

</details>

### [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684)
*Jiaqi Li, Yutong Bian, Yanglin Zhang et al.* · `cs.CL` · arXiv:2612.13684v1 · relevance 0.11

- **In one sentence**: AmphionLive is an open-source full-duplex voice agent that pairs a fast always-on speech front end with an asynchronous backend LLM for tool calls, releasing a synthetic two-channel dialogue corpus (EmiliaDuplex), 1.7B/4B/9B models, and an agent harness.
- **In plain words**: Most voice assistants take turns: you speak, they wait, then they answer. This paper describes an open system that can listen and talk at the same time, so it can report progress on a longer task, accept interruptions, and take corrections while a background AI model is still working. The authors built a training dataset of about 55.8k hours of generated multilingual two-channel conversation and adapted public text language models into this voice setup.
- **Why it matters**: The main reported claim is that the 9B model keeps latency low, turns taking natural, and leads other open full-duplex models on tool use in the listed benchmarks; the text does not give the full comparison, so these results need checking against the paper. It may matter for building voice assistants that do real work (such as running code or tools) without going silent, and the release of data, models, and code is useful for others to test that.
- **Background needed**: - Full-duplex: speaking and listening at the same time, as in a phone call, rather than alternating turns.
- LLM (large language model): the text AI system that generates responses.
- Tool calling: the model triggers outside actions such as running code or looking up information.
- Barge-in: a user interrupting the system mid-speech.
- Turn-taking decisions: deciding when to speak, wait, or yield, here made every 80 milliseconds.
- LoRA: a lightweight way to adapt a large model by training a small add-on, instead of retraining the whole model.
- Synthetic data: training conversations generated by other systems rather than recorded from people.
- Benchmarks: standard test suites (e.g., Full-Duplex-Bench, VoiceBench) used to compare models. · level: research-level

<details><summary>Original abstract</summary>

We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and tool calls while letting users hear progress, interrupt, or steer ongoing tasks. Our data and models handle interleaved speech and typed or pasted text, including code, exact identifiers, and mid-call corrections. EmiliaDuplex provides 55.8k generated hours of multilingual two-channel dialogue. To our knowledge, it is the first public corpus for interaction models with asynchronous delegation. Our AmphionLive-1.0 suite (1.7B, 4B, and 9B) adapts public text LLMs via lightweight single-node LoRA training into a Thinker-Talker frontend that makes turn-taking and barge-in decisions every 80 ms, letting speaking, tool calling, and listening run concurrently in real time. Across Full-Duplex-Bench v1.0, v1.5, and v3, $\tau$-Voice, VoiceBench, and OpenAudioBench, AmphionLive-1.0-9B delivers low latency with natural turn-taking and leads evaluated open full-duplex models on tool use. We open-source the dataset, models, and the AmphionLive agent harness, which integrates directly into DeepSeek Harness, Pi, Claude Code, and Codex CLI. The release is at https://github.com/AmphionTeam/AmphionLive and the live demo page is at https://amphionlive.github.io

</details>

## Computer vision

### [Long-Term Textual-Visual Memory for Streaming Video Understanding](https://arxiv.org/abs/2612.12581)
*Haijun Xiong, Junjie Zhou, Hao Wang et al.* · `cs.CV` · arXiv:2612.12581v1 · relevance 0.17

- **In one sentence**: TriMem proposes a streaming video understanding framework that jointly keeps a recursively updated textual memory and two visual memories (static and dynamic) with distinct update rules under a fixed memory budget.
- **In plain words**: The paper addresses how an AI system can follow a video that keeps arriving, such as a live feed, without running out of storage or computing power. The authors split its memory into three parts: a running text summary of what has happened, a compact store for unchanging scenes, and a store for brief, changing details that is trimmed by how much new information each frame carries. The abstract reports state-of-the-art results on streaming benchmarks and some transfer to offline long-video tests.
- **Why it matters**: Keeping both high-level meaning and fine visual detail within a fixed memory budget is a practical tension for any system that watches video over long periods, such as monitoring or assistive tools. The claims rest on the abstract alone, so the size of the gains and how they compare to other methods are not clear from this text.
- **Background needed**: - Streaming video understanding: a model must process frames as they arrive, without seeing the whole video in advance.
- Bounded memory: the system can only store a limited amount of past information, so it must decide what to keep.
- Visual memory: stored image features from earlier frames; textual memory: a running written summary of earlier content.
- Entropy-aware compression: shrinking data in a way guided by how much information (uncertainty) each piece carries.
- Backbone: the underlying pretrained model that the method is built on; "consistent gains across backbones" means it helped several such models.
- Benchmark: a standard test dataset used to compare methods. · level: research-level

<details><summary>Original abstract</summary>

Streaming video understanding requires models to retain relevant history from continuously arriving observations under bounded memory and computation. Existing methods typically rely on either visual or textual memory, making it difficult to preserve both long-term semantic context and fine-grained visual evidence. To address this limitation, we propose TriMem, which, to the best of our knowledge, is the first framework for streaming video understanding to jointly maintain a recursively updated textual memory and separate persistent static and dynamic visual memories with distinct update rules. The textual memory compactly accumulates historical semantics, while the static visual memory consolidates static content through spatiotemporal merging into region-level representations. In contrast, the dynamic visual memory selectively retains transient evidence through entropy-aware temporal compression and adaptive capacity allocation. Together, the three memories combine high-level semantic context with fine-grained historical visual evidence under a fixed memory budget. Extensive experiments on streaming video understanding benchmarks demonstrate state-of-the-art performance and consistent gains across backbones with different capacities. TriMem also transfers effectively to offline long-video benchmarks, demonstrating its applicability beyond streaming scenarios. Code will be available at https://github.com/Haijun-Xiong/TriMem

</details>

### [Learning Generalist CT Representations through Heterogeneous Multi-Model Distillation](https://arxiv.org/abs/2612.13337)
*Praveenbalaji Rajendran, Mingzhe Hu, Shansong Wang et al.* · `cs.CV` · arXiv:2612.13337v1 · relevance 0.16

- **In one sentence**: MOSAIC is a resolution-flexible, multi-teacher self-supervised distillation framework that combines feature-level distillation from several medical imaging foundation models with an I-JEPA masked-feature prediction objective to learn CT slice representations from about 1.5M 2D slices.
- **In plain words**: Medical imaging AI models are often built for one fixed image size and one narrow job, and training large general ones is expensive. This paper proposes a way to combine several existing expert models for CT scans into one smaller model that can handle images of different sizes. The authors report that across tasks such as question answering about images, classification, segmentation, registration, and survival prediction, it matched or beat the expert models it learned from.
- **Why it matters**: It offers a lower-cost route to a general-purpose CT model by reusing existing expert models rather than massive new pretraining. The text does not show how well this holds beyond the reported benchmarks, so the practical value is still to be judged.
- **Background needed**: - Foundation model: a large model pretrained on broad data that is then adapted to many downstream tasks.
- Self-supervised learning: training on unlabeled data by hiding part of the input and predicting it.
- Knowledge distillation: training a student model to reproduce the outputs or internal features of one or more teacher models.
- I-JEPA: a method that predicts the internal representation of masked image regions, not their raw pixels.
- CT (computed tomography): 3D X-ray imaging, here handled as a set of 2D slices.
- Downstream tasks: applications like segmentation or classification that the learned model is later used for.
- The text gives no details on architectures, teacher models, dataset sources, or exact scores. · level: research-level

<details><summary>Original abstract</summary>

In medical imaging, foundation models (FMs) have emerged as powerful backbones for a wide range of downstream tasks.However, existing FMs are constrained by fixed input resolutions, fragmented task-specific knowledge, and the need for large-scale training corpora and substantial computational resources. To address these limitations, we propose multiteacher consolidation through self-supervised agglomerative distillation for computed tomography (MOSAIC), a resolution-flexible multi-teacher self-supervised distillation framework for CT representation learning that consolidates complementary knowledge from diverse medical imaging FMs. Specifically, MOSAIC integrates feature-level distillation from multiple expert teachers with an image-based joint-embedding predictive architecture (I-JEPA) objective, enabling the model to learn robust anatomical, semantic, and contextual representations from multi-resolution computed tomography (CT) slices by predicting masked target features. We evaluated MOSAIC across various clinically relevant validation benchmarks spanning visual question answering (VQA), classification, segmentation, image registration, and survival prediction. Across these tasks, MOSAIC consistently outperformed or matched its teachers, demonstrating the effectiveness of consolidating complementary FMs into a unified, resolution-flexible CT representation model utilizing ~1.5M 2D CT slices rather than massive-scale pretraining.

</details>

## Reinforcement learning

### [A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning](https://arxiv.org/abs/2612.11873)
*Adrian Mircea Nenu, Satya Prakash Dash, Victor M. Yeom-Song et al.* · `cs.LG` · arXiv:2612.11873v2 · relevance 0.34

- **In one sentence**: A survey that unifies expectation-maximization (EM) methods for deep reinforcement learning policy optimization under a "materialize-then-project" framework, organizing them by changes to the E-step and M-step and consolidating practical implementation techniques.
- **In plain words**: This paper reviews a family of training methods that teach an AI agent how to act to get good outcomes, by treating "being optimal" as evidence and working out which actions best explain it. It sorts many existing methods into one common recipe: first build a reweighted target for the behavior, then train a model to match it. The authors also test a subset of the practical tricks these methods rely on and share code.
- **Why it matters**: Many recent systems, including robot controllers, offline learning, and language model fine-tuning, use variants of this approach, so a shared framework may help compare them. The text does not show how much the empirical checks change conclusions, so the practical value is unclear from the abstract alone.
- **Background needed**: - Reinforcement learning: an agent learns by trying actions and receiving rewards.
- Policy: the rule that maps situations to actions.
- Advantage: how much better an action turned out than average expected from that situation.
- Expectation-maximization (EM): an iterative method that alternates between guessing hidden quantities (E-step) and refitting a model to those guesses (M-step).
- Maximum-likelihood estimation: choosing model settings that make observed data most probable.
- Trust region: a limit on how far each update can change the policy, for stability.
- Temperature: a setting that controls how sharply the reweighting favors high-advantage actions. · level: research-level
- Matched keywords: reinforcement learning, offline RL

<details><summary>Original abstract</summary>

Policy optimization is a central problem in reinforcement learning (RL) for which many approaches have been developed to address convergence, stability, and sample efficiency. Expectation-Maximization (EM) brings a probabilistic perspective on policy optimization, viewing it as maximum-likelihood estimation in a latent-variable model, spanning continuous control and robotics, offline RL, preference-based alignment of large language models, self-training with verifiable rewards, learning in world models, diffusion and flow-matching models. In this view, optimality is introduced as observed evidence, and policy optimization is accomplished by inferring which actions are most likely conditioned on achieving future returns. We survey and unify EM-based methods for policy optimization in deep RL through a framework that we term materialize-then-project. In the canonical E-step, a non-parametric target policy is materialized by reweighting an anchor policy by exponentiated advantages, and in the M-step, a parametric policy is projected onto that target through weighted maximum-likelihood estimation. We organize the surveyed literature according to modifications that methods make to the canonical EM loop's E-step or M-step. In addition, we consolidate the practical implementation techniques, including temperature adaptation, advantage estimation and filtering, and trust-region constraints. Finally, we empirically examine a subset of these techniques and provide diagnostics, code-level optimizations, and reproducible implementations.

</details>

### [Beyond Pooled Corruption Scores: A Frozen-Support Audit for Offline Reinforcement Learning](https://arxiv.org/abs/2612.12125)
*Yi Liu* · `cs.LG` · arXiv:2612.12125v1 · relevance 0.23

- **In one sentence**: Proposes a frozen-support auditing protocol for corruption-robust offline RL that reports where a method intervenes relative to behavior support, rather than only pooled AUC or policy return, and reports that dense-region reward corruption is systematically missed by several robust methods.
- **In plain words**: Offline reinforcement learning trains a decision-making agent from a fixed log of past experience, and some of that log may be corrupted, for example by wrong reward numbers. This paper argues that the usual way of scoring how well a method catches corrupted entries hides important details. The authors propose an audit that fixes the set of corruptions, estimates which situations the logged data covers densely or rarely, and checks where the method removes or keeps suspicious entries.
- **Why it matters**: The central claim is that corruption placed in densely covered regions is easier for a model to fit and is less often flagged, a pattern the authors report across nine paired task-corruption settings on D4RL data and in two existing robust methods. This matters for anyone judging robust learning methods by a single summary score, though the text does not show how far the pattern generalizes beyond the benchmarks tested.
- **Background needed**: - Offline RL: learning a policy only from a fixed dataset of past actions, with no new interaction with the environment.
- Behavior support: the set of states and actions that the logged data actually covers; rare-clean entries are valid but uncommon ones.
- Corruption: deliberately altered training entries (here mainly reward values) used to test robustness.
- AUC (area under the ROC curve): a 0 to 1 score for how well a detector ranks corrupted entries above clean ones; 0.5 is chance.
- False-intervention rate: the share of clean entries wrongly removed or down-weighted.
- D4RL: a standard public benchmark collection of offline RL datasets.
- Huber loss, Q-learning, Decision Transformer: standard tools for robust value learning and sequence-based policy learning; the paper names RIQL and RDT as examples. · level: research-level
- Matched keywords: reinforcement learning, Q-learning

<details><summary>Original abstract</summary>

Corruption-robust offline reinforcement learning is commonly evaluated by policy return or pooled corruption ranking. These summaries do not reveal where a method intervenes relative to behavior support. This matters because rare clean transitions provide state-action coverage, while corruption in dense regions can be easy to fit and receive little suppression. We introduce frozen-support auditing, a controlled protocol that estimates behavior support before corruption, holds the perturbation multiset fixed, and measures rare-clean false intervention, dense-corrupt recall, and support-matched ranking. Across three datasets from the Datasets for Deep Data-Driven Reinforcement Learning (D4RL) benchmark, moving reward corruption toward dense support increases pooled area under the receiver operating characteristic curve (AUC) in all nine paired task--corruption units while decreasing dense-corrupt recall in all nine. With scores calibrated separately in each placement arm, recall falls by 5.0 percentage points at a fixed 10\% rare-clean false-intervention rate. The dense-corrupt miss persists across intervention budgets, a cross-fitted behavior-likelihood support estimator, and support-preserving action corruption. Huber attenuation in robust implicit Q-learning (RIQL) and reward Gaussian attenuation in Robust Decision Transformer (RDT) exhibit the same allocation imbalance. A calibration decomposition isolates an additional rare-clean cost from arm-specific normalization, while Bellman probes connect rare-clean removal to coverage loss and dense-corrupt retention to bias. Frozen-support auditing turns corruption evaluation from a pooled ranking test into a coverage-aware operating-point analysis.

</details>

## AI safety and alignment

### [Agentic AI Red Teaming Framework in the Military Domain](https://arxiv.org/abs/2612.13035)
*Clara Maathuis, Kasper Cools, Danial Hawari* · `cs.CR` · arXiv:2612.13035v1 · relevance 0.25

- **In one sentence**: The paper proposes a four-layer Agentic AI Red Teaming Framework for military AI, using a socio-technical Systems of Systems approach and an attack taxonomy instantiated on AI-enabled Decision Support Systems and Autonomous Weapon Systems.
- **In plain words**: Militaries are putting AI into decision-making and weapons systems, so they need structured ways to test how those systems could be attacked or fail. This paper describes a framework for doing that: it moves from identifying threats, to generating attack scenarios, running them, and finally judging how they would affect the mission. The text applies its attack categories to two example uses, decision-support tools and autonomous weapons, but it does not report measured test results.
- **Why it matters**: Red teaming (deliberately trying to break a system to find its weaknesses) is a common safety practice, and applying it to military AI bears on trust, human oversight and governance of these systems. The text is a framework description, so its practical value depends on how it is tested and adopted, which the summary cannot establish.
- **Background needed**: - Red teaming: a team plays the attacker to expose weaknesses in a system before real adversaries do.
- Agentic AI: AI systems that pursue goals and take multi-step actions with some autonomy, not just answer single prompts.
- Decision Support Systems (DSS): software that helps humans make decisions by analysing information and suggesting options.
- Autonomous Weapon Systems (AWS): weapons that can select and engage targets with limited or no direct human control.
- Systems of Systems (SoS): many independent systems working together, so failures can spread in unexpected ways.
- Socio-technical approach: treating technology, people, organisations and rules as one interacting whole.
- Attack taxonomy: a classified list of possible kinds of attack used to organise testing.
- Only the abstract-level text was provided; details of the methods, case results and validation are not available here. · level: research-level
- Matched keywords: red teaming

<details><summary>Original abstract</summary>

As Artificial Intelligence (AI) becomes increasingly embedded in military decision-making and operational systems, developments that take a rigorous and mission-oriented approach to adversarial assessment are necessary. To this end, this research introduces an Agentic AI Red Teaming Framework for the military domain that is designed to capture the security and safety robustness together with the operational trustworthiness of AI systems. It does so by adopting a socio-technical and Systems of Systems (SoS) approach in conditions of uncertainty across four layers: goal and profiling, adversarial scenario generation, execution, and impact assessment which enables a systematic progression from threat identification to mission-level consequence analysis. To this end, the framework is including an attack taxonomy which is further instantiated on AI-enabled DSS (Decision Support Systems) and AWS (Autonomous Weapon Systems) use cases across the process lifecycle that includes phases such as threat modelling and assessment. Through this framework, the research contributes to the development of responsible and trustworthy military AI systems that account for human-AI teaming, operational constraints, and governance obligations under conditions of uncertainty.

</details>

### [Robustness in Foundation Models](https://arxiv.org/abs/2612.12299)
*Ghassan AlRegib, Mohit Prabhushankar* · `cs.LG` · arXiv:2612.12299v1 · relevance 0.25

- **In one sentence**: A survey that organizes robustness research for foundation models across their full lifecycle (pretraining, adaptation, deployment) using three paradigms (a priori, a posteriori, post hoc) and extends the topic to socio-technical factors like accountability, fairness, and privacy.
- **In plain words**: This is a review paper about how reliable large general-purpose AI models are, meaning how well they keep working when conditions change or when people try to misuse them. Its main idea is that robustness is not checked once at the end but is built in and maintained at every stage, from training through to everyday use. The authors sort existing research into a shared framework and argue that reliable AI depends on training methods, adaptation methods, transparency tools, and governance processes working together.
- **Why it matters**: The text frames robustness as a lifecycle property rather than a single technique, which may help researchers and policy readers compare work across stages. The text does not report new experimental results, so its practical value depends on how useful readers find the organizing framework.
- **Background needed**: - Foundation model: a large AI model trained on broad data, then adapted to many tasks (e.g., language or image models).
- Robustness: a model's ability to keep performing reliably under changed inputs, new settings, or adversarial attacks.
- Pretraining: the initial large-scale training phase before a model is adapted.
- Alignment: steering a model's behavior toward human goals and values, often via feedback-based training.
- Red teaming: deliberately probing a model for failures or harmful outputs.
- Self-supervised learning: training on unlabeled data by predicting parts of the data itself.
- Uncertainty quantification: estimating how confident a model should be in its outputs. · level: intermediate
- Matched keywords: alignment, red teaming

<details><summary>Original abstract</summary>

Foundation models have transformed artificial intelligence by providing general-purpose representations that can be adapted to a wide range of tasks and modalities. As these models become increasingly integrated into real-world systems, robustness can no longer be viewed as a single property evaluated at deployment. Instead, robustness emerges throughout the entire lifecycle of a foundation model, from pretraining and adaptation to deployment, monitoring, and human interaction. This survey presents a unified framework for robustness in foundation models based on three complementary paradigms: a priori robustness, which shapes representations during pretraining; a posteriori robustness, which adapts and aligns models after training; and post hoc robustness, which evaluates and safeguards models during deployment. We introduce primary and secondary robustness as complementary perspectives on the learning problem and use them to analyze self-supervised learning, transformers, multimodal fusion, task-specific adaptation, alignment, representation editing, red teaming, explainability, and uncertainty quantification. We further extend robustness beyond technical model properties to include socio-technical deployment factors such as accountability, fairness, privacy, human-AI interaction, and operational adoption. By organizing existing research through a lifecycle perspective, we show that robust foundation models arise not from a single technique, but from the interaction of learning objectives, adaptation mechanisms, transparency tools, and governance processes that collectively support reliable and trustworthy deployment.

</details>

## Interpretability

### [Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](https://arxiv.org/abs/2612.13645)
*Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli et al.* · `cs.AI` · arXiv:2612.13645v1 · relevance 0.25

- **In one sentence**: The paper applies a sparse autoencoder (SAE) to the weight vectors, rather than the activations, of the OpenVLA-Libero10 vision-language-action robot model to steer its behavior at inference time, comparing it against prompt-based and prior weight-space baselines on long-horizon LIBERO-10 tasks.
- **In plain words**: Robot AI models that take camera images and language instructions and output physical actions are hard to inspect, and their mistakes can have real physical consequences. This paper tries to nudge such a robot's behavior while it runs, without retraining it, by adjusting internal features that an SAE identifies. The authors report that their method shortens execution time by 0.5 to 1.42 seconds and sometimes improves task success for the concept "fast" at certain steering strengths.
- **Why it matters**: Interpretability for robot models is less developed than for language models, and this work offers one concrete way to test whether a concept inside the model can be dialed up or down. The text also mentions "asymmetries in concept controllability," which may matter for safe deployment, but the abstract gives few details on how general these findings are.
- **Background needed**: - Vision-Language-Action (VLA) model: a neural network that takes images and text instructions and outputs robot motor commands.
- Sparse autoencoder (SAE): a method that learns a larger set of simpler, more readable internal features from a model's internal representations.
- Steering: changing a model's behavior at run time by amplifying or suppressing a chosen internal feature.
- Weight-space vs. activation-space: activations are signals produced while the model runs on an input; weights are the fixed parameters learned in training. This paper steers the weights.
- Polysemantic: a single internal unit that responds to several unrelated concepts at once, which SAEs try to separate.
- LIBERO-10: a benchmark of ten long multi-step robot manipulation tasks in simulation.
- Inference time: when a trained model is being used, as opposed to during training. · level: research-level
- Matched keywords: interpretability, sparse autoencoder

<details><summary>Original abstract</summary>

Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability methods. We address both challenges via inference-time steering. We apply a Sparse Autoencoder (SAE) based steering method that operates directly on weight vectors rather than activations, disentangling polysemantic features to precisely amplify target concepts without additional training data. Using OpenVLA-Libero10 on long-horizon tasks, we first benchmark prompt based and prior weight space steering baselines. Our proposed SAE based steering reduces execution time by 0.5-1.42 seconds and improves task success at certain steering strengths on LIBERO-10 for the concept "fast". Our work establishes the effectiveness of SAE-based weight-space steering framework for VLA models and surfaces fundamental asymmetries in concept controllability, offering key insights for safe, interpretable robot deployment. Code: https://github.com/sweta-98/RSAI_VLA_interp

</details>

### [Advancing broad learning through structured feature generation](https://arxiv.org/abs/2612.12941)
*Mario Mallea, \`Angela Nebot, Francisco Mugica* · `cs.LG` · arXiv:2612.12941v1 · relevance 0.16

- **In one sentence**: The paper proposes Structured Broad Learning System (SBLS), which replaces the independent random features of the classic Broad Learning System with features built from a structured random basis, reporting better accuracy, noise robustness and interpretability than BLS on classification and regression benchmarks.
- **In plain words**: Neural networks usually need long, repeated training to learn well, which is costly when data is scarce. This paper looks at a faster alternative, the Broad Learning System, which builds many hidden features from random settings and only fits the final output step. The authors change how those random features are generated, using a structured rather than purely independent random pattern, and report that this makes individual features more specialized and less redundant.</plain>
<parameter name="why">The work is a fairly direct attempt to get more out of cheap, randomly initialized models without adding depth or heavy optimization, which may matter for small-data settings. The text does not give enough detail on the benchmarks, sizes of the gains, or comparisons to other methods to judge how large the improvement is, so it should be read as a promising idea rather than a settled result.</plain>
<parameter name="background">Random feature models: a network whose hidden weights are set randomly and never trained, with only the output layer fitted.
Broad Learning System (BLS): a random-feature model that stacks many random feature groups ("nodes") side by side and solves the output weights in one step, which makes it fast and incremental.
Redundancy: when many hidden units learn nearly the same thing, wasting capacity.
Inductive bias: built-in assumptions in a model's design that guide what it learns from limited data.
Reservoir computing: a related family of methods that also uses fixed random internal networks.
Interpretability: how easily a person can understand what each internal unit represents.</plain>
<difficulty>intermediate</difficulty>
</invoke>
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Deep neural networks achieve strong performance in big data scenarios, while requiring extensive iterative parameter optimization, making them inefficient and suboptimal in scarce data scenarios. Broad Learning System (BLS) has gained popularity as an efficient, effective, and incremental learning model. BLS relies on independent and identically distributed random feature generation. Although efficient, the literature has shown that this approach can lead to suboptimal and redundant representations. This paper introduces Structured BLS (SBLS), a novel reinterpretation of BLS components. SBLS enhances latent features by incorporating a structured random basis, which provides a beneficial inductive bias that promotes neuronal specialization to learn specific patterns in the data while reducing the redundancy issue of the classic BLS. Experimental results in various classification and regression datasets demonstrate that SBLS outperforms BLS in terms of performance, robustness to noise, and interpretability, while remaining efficient and easy to deploy. Our findings emphasize the need for focused feature generation through random weights in neural networks and reservoir computing. In fact, we are transitioning from a chaotic to a controlled exploration of patterns. Moreover, we illustrate how our approach can incorporate task-specific knowledge into neuron behavior by design. SBLS has practical implications for real-world applications that involve data scarcity. By refining the way randomness is exploited in neural networks, our work challenges the conventional wisdom that improved performance requires deeper architectures or complex optimization strategies. Instead, we show that intelligent feature generation can unlock significant gains at minimal additional cost

</details>

## AI for mathematics

### [MLP-Bench: Towards End-to-End Formal Research Assistance in Machine Learning Theory](https://arxiv.org/abs/2612.11740)
*Yaowenqi Liu, Ruida Wang, Rui Pan et al.* · `cs.LG` · arXiv:2612.11740v1 · relevance 0.24

- **In one sentence**: MLP-Bench is a 360-problem Lean benchmark testing whether LLMs can help formalize and verify machine learning theory, covering forward construction (formalizing statements and proving them) and backward verification (judging proofs and locating the first error).
- **In plain words**: This paper asks whether AI language models can help write and check the mathematical proofs behind machine learning theory. The authors built a test set of 360 problems across 16 topics, written in Lean, a computer language that mechanically checks every logical step. Across 11 models, writing correct formal statements was hard, with the best auto-formalization reaching a 27.5% match rate against reference statements, and specialized proof models solved none of the proving problems. Models did better at finding errors by constructing a Lean-checked counterexample than by trying to prove each step.
- **Why it matters**: It measures a gap between general math ability and the rigor needed for trustworthy ML theory, where hidden assumptions often matter. The text reports low scores, so it shows current limits more than progress, and its wider impact is not established from this abstract alone.
- **Background needed**: - Lean: a proof assistant language where every claim is checked by computer, so a proof either compiles or fails.
- Formal theorem / statement: a precise, machine-readable version of a math claim, including all assumptions.
- Auto-formalization: having an AI translate a natural-language theorem into Lean code.
- Bidirectional equivalence (BEq) pass rate: a check that the AI's Lean statement and the reference statement imply each other; the share that passes is the score.
- Implicit assumptions: conditions a human writer takes for granted but that a formal statement must state explicitly.
- Refutation / counterexample: showing a claim is false by exhibiting a case that breaks it.
- Theorem prover: a model that tries to produce a complete formal proof. · level: research-level
- Matched keywords: Lean, mathematical reasoning

<details><summary>Original abstract</summary>

Large language models (LLMs) have demonstrated strong mathematical reasoning and autonomous research abilities, yet whether they can assist the rigorous construction and verification of machine learning (ML) theory remains underexplored. Since ML theory rests on precise assumptions and derivations, we ground our study in Lean, which mechanically checks every derivation against its stated assumptions. Mirroring how theory is actually developed and refereed, we frame formal ML theory research as two complementary capabilities: forward construction, which assists theory derivation, and backward verification, which assists reviewing. We instantiate this framework in the Machine Learning Lean Proof Benchmark (MLP-Bench), a 360-problem benchmark spanning 16 topics. Forward construction is realized by two tasks, formalizing natural-language (NL) theorems into Lean statements and proving given Lean statements. Backward verification is realized by a third task, judging whether a proof is correct and, if not, localizing the first erroneous step with Lean-checked evidence. Evaluating 11 models, forward construction remains challenging. Auto-formalization reaches at most a 27.5% bidirectional equivalence (BEq) pass rate against gold Lean statements, with omitted implicit assumptions a major failure mode, and specialized provers solve 0.0% of theorem-proving problems. In backward verification, models localize errors more reliably by constructing Lean-checked refutation than by attempting to prove each step. To our knowledge, MLP-Bench is the first Lean benchmark for end-to-end LLM assistance in ML theory research.

</details>

### [Constitutional Multi-Order Recursive Self-Improvement: Anytime-Valid Statistical Gating and Sandboxed Meta-Optimization](https://arxiv.org/abs/2612.11856)
*Geunbin Yu (Classic Mate), Inho Choi (Classic Mate)* · `cs.AI` · arXiv:2612.11856v1 · relevance 0.20

- **In one sentence**: PESCO-RSI is a constitutional architecture for recursively self-improving AI agents that separates an immutable, hash-pinned verification kernel from mutable policies, proposers, and meta-optimizers, and gates every promotion with anytime-valid statistical tests and fail-closed kill-switches, evaluated mainly on Lean 4 theorem proving.
- **In plain words**: The paper studies AI systems that rewrite their own prompts, search strategies, and code to get better over repeated rounds. The authors argue that without fixed outside rules, such self-edits can look like progress while hiding real losses, such as a score rising only because answers got cut off. They describe a layered design where a locked-down checker decides whether each change is accepted, and report results on automated math proof tasks and a small language model.
- **Why it matters**: The main concern is that repeated self-modification can fool its own tests, which matters for any system that tunes itself against benchmarks. The reported evidence is from the authors' own experiments with specific setups, so it shows the control mechanisms working in those cases rather than establishing general safety; the link to wider practice is plausible but not demonstrated in the text.
- **Background needed**: - Recursive self-improvement: an AI system modifying itself across generations, with each change tested before being kept.
- Multiple-testing inflation: checking many variants against the same data makes chance wins look like real gains.
- Holdout set: test data kept unseen during tuning so results are not overfit.
- False discovery rate (FDR) control: a method for limiting the share of false "wins" when testing many candidates.
- Martingale betting tests: sequential statistical tests that stay valid no matter when you stop looking.
- Lean 4: a proof assistant where machine-checked mathematical proofs are written and verified.
- Truncation: cutting off model output at a fixed length, which can inflate scores that count only short, partial answers.
- Percentage points (pp): the absolute difference between two percentages. · level: research-level
- Matched keywords: Lean, theorem proving

<details><summary>Original abstract</summary>

Self-improving agent architectures modify their own prompts, search policies, or source code to raise task performance across iterations. Without an immutable statistical and structural boundary, multi-generation self-modification degrades through sequential multiple-testing inflation, proxy reward hacking under fixed-length output truncation, and silent capability regression. We present PESCO-RSI, a constitutional multi-order recursive self-improvement architecture separating an immutable SHA-256-pinned verification kernel (Ring 0) from mutable task policies (Order 1), evolutionary proposer archives and multi-file code-patch synthesizers (Order 2), and telemetry-driven meta-optimizers (Order 3). Candidate promotions are governed by a single-exposure holdout ledger, dual predictable Online Newton Step betting martingales, SAFFRON online FDR control, an asymmetric regression-to-rescue bound, and seven fail-closed kill-switches. In Lean 4 theorem proving, Order-1 evolution promotes five consecutive sealed generations (v34-v38) with zero anchor regressions. At Order 2, an archive with compositional AST predicate synthesis achieves 5/5 Ring 0 promotions on unseen cohorts at budget parity ($K=27$, $+0.1832$ mean utility gain, $0/48$ anchor regressions), while a hybrid two-tier router verifies multi-file Python patches in isolated detached worktrees. At Order 3, meta-optimizer evolution at outer-loop parity ($R_{\mathrm{outer}}=3$) yields $+0.0054$ held-out gain with lower policy complexity ($5 \to 4$), and verifier-grounded curriculum co-evolution lifts unseen algorithmic solve rate from $41.67\%$ to $100.00\%$ ($p = 4.4 \times 10^{-5}$). On paired 4B language model traces ($n=64$), the control plane intercepts a $+14.06$ pp truncation illusion concealing a $-24.62$ pp completed-response drop.

</details>

## Robotics and embodied AI

### [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611)
*Zijing Hu, Fengda Zhang, Kesen Zhao et al.* · `cs.RO` · arXiv:2612.13611v1 · relevance 0.17

- **In one sentence**: VAGA proposes a method that uses changes in robot body-part motion to find action boundaries in demonstration videos, then has a vision-language model group those events into subtask labels for training robot planning and control policies.
- **In plain words**: Many robot training datasets only say what the whole task is, such as "make a sandwich," without marking when each smaller step starts and ends. This paper tackles that gap by first spotting moments when the robot's moving parts change how they move, then using the video frames around those moments to help an AI model label the steps. The authors report better timing of these labels on their own human-annotated benchmark and better results when the labels are used to train downstream robot systems.
- **Why it matters**: Labeled subtasks are a practical bottleneck for training robots that plan in steps, so a more accurate and scalable way to produce them could matter for robot foundation models. The text does not give the size of the gains or compare against every alternative, so how broadly it generalizes is unclear.
- **Background needed**: - Robot foundation models: large models trained on many robot demonstrations.
- High-level policy: a planner that breaks a task into smaller steps.
- Low-level VLA (vision-language-action) policy: a model that turns an instruction and camera images into motor actions.
- Subtask annotation: labeling when each smaller step begins and ends in a video.
- Vision-language model (VLM): an AI that reads images and text together; here it is used to write step labels.
- World model: a model that predicts how the scene will change after actions.
- Episode-level instruction: one description for the whole demonstration rather than per step. · level: research-level

<details><summary>Original abstract</summary>

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation. Existing approaches based on vision-language models (VLMs) can overlook key events in robot videos, limiting the accuracy of subtask annotations. To address this issue, we propose Visual Action-Grounded subtask Annotation (VAGA). Our key insight is that visual observations around changes in the motion patterns of individual robot body parts provide key evidence of task progress. VAGA detects visual signal changes to localize action event boundaries, then uses visual evidence from boundary frames to guide a VLM in aggregating action events into subtasks. Experiments on our human-annotated VAGA-Bench and downstream robot learning tasks demonstrate improved temporal annotation quality and effective supervision for high-level policies, VLA models, and world models. The project page of this work is available at https://hu-zijing.github.io/VAGA/

</details>

### [WorldTruth: Benchmarking Failure Fidelity in Robotic World Models](https://arxiv.org/abs/2612.11851)
*WorldMind Team* · `cs.RO` · arXiv:2612.11851v1 · relevance 0.17

- **In one sentence**: WorldTruth is a benchmark of 506 failure-mode templates for testing whether robotic world models faithfully simulate failed manipulation actions, scored across visual, temporal, action, physical, and failure-event consistency.
- **In plain words**: Robot "world models" are AI systems that predict what will happen when a robot acts, so robots can practice in imagination before moving for real. This paper points out that these models sometimes show a successful result even when the robot's action would actually fail, which can make a robot's plan look safer than it is. The authors built a test suite of failure cases, covering things like missed grasps, misplacements, and two-arm coordination slips, and used it to check how well existing models show those failures.
- **Why it matters**: If a simulator hides failures, policies tested inside it may look better than they really are, so a way to measure this matters for safe robot evaluation. The text does not report how large the problem is in practice beyond its evaluation of existing models, so the scale of impact is unclear.
- **Background needed**: - World model: an AI that predicts future video or states given past observations and actions.
- Policy: the control rule a robot uses to choose its actions.
- Policy evaluation: testing how good a robot's behavior is, often in simulation before real trials.
- Grasping and bimanual manipulation: picking up objects, including with two arms.
- Benchmark: a standard set of test cases used to compare systems.
- Hallucination (here): the model producing a plausible-looking but incorrect outcome, in this case a success that should have been a failure. · level: intermediate

<details><summary>Original abstract</summary>

Robotic world models simulate action consequences for planning and policy evaluation. When they simulate successful outcomes for failed robot actions, this success hallucination obscures risks and leads to overly optimistic policy assessments. To address this problem, we introduce a benchmark for evaluating whether world models faithfully simulate robot action failures. We propose a failure mode taxonomy comprising approach and localization failures, contact and grasping failures, motion and bimanual coordination failures, and placement failures. Scenarios cover object handling, bimanual manipulation, and other tabletop operations. Building on this taxonomy, an agent-driven harness constructs and reviews robot executions through iterative task-program refinement, yielding a benchmark of 506 task-specific failure-mode templates. We then establish an evaluation framework covering visual fidelity, temporal stability, action consistency, physical consistency, and failure-event consistency. We evaluate text-conditioned and action-conditioned world models on our benchmark alongside successful scenarios for comparison, and analyze the limitations of existing world models.

</details>

## Security and cryptography

### [Topology-Induced Equilibrium-SAT-Based Post-Quantum Cryptography](https://arxiv.org/abs/2612.12393)
*Keum-Bae Cho* · `cs.CR` · arXiv:2612.12393v1 · relevance 0.15

- **In one sentence**: Proposes a noise-free public-key cryptosystem that combines an Equilibrium-SAT cryptosystem (from arXiv 2025) with a key-generation step that uses a graph topology (Toroidal Binomial Lattice and Modular Stride Encapsulation) built from SAT and Hamiltonian Cycle structures to restrict generated keys to a common "Topology Invariant."
- **In plain words**: Most post-quantum encryption schemes, which are meant to resist attacks from future quantum computers, rely on adding random noise or hiding a mathematical structure. This paper proposes a different approach: it shapes the way public keys are generated, using a fixed geometric pattern, so that keys avoid the easy-to-break cases and no deliberate noise is needed. The text describes the design but, as far as the summary shows, gives no security analysis or test results.
- **Why it matters**: It is an attempt to get hardness from the structure of how keys are generated rather than from noise, which is a different design direction in post-quantum cryptography. The text does not show whether the construction is secure against known attacks, so its practical value is unclear until independent analysis is published.
- **Background needed**: - Public-key cryptography: a public key encrypts messages and a private key decrypts them; security depends on a problem being hard to reverse without the private key.
- Post-quantum cryptography: schemes designed to resist attacks by quantum computers.
- NP-complete problems: a class of hard combinatorial puzzles. SAT asks whether a set of logical conditions can all be true at once; Hamiltonian Cycle asks whether a graph has a route visiting every node exactly once.
- Worst-case hardness: a problem can be hard in general yet have many easy instances; the paper argues key generation must avoid those easy instances.
- Noise-based schemes: add small random errors to hide the secret; the paper aims to avoid this.
- Equilibrium-SAT cryptosystem: the earlier scheme (arXiv 2025) that this work builds on; its details are not given in the text. · level: research-level

<details><summary>Original abstract</summary>

Current post-quantum public-key cryptography (PQC) establishes computational asymmetry by introducing noise or errors or by concealing algebraic or combinatorial structures. Noise-based schemes require careful parameter selection and implementation overhead, while structure-hiding approaches may leave residual information that provides clues for recovery attacks. Although many NP-hard problems have been studied as mathematical foundations for cryptography, worst-case hardness alone does not guarantee that cryptographically hard instances are consistently generated during public-key generation. In this work, we propose a new topology as a Hardness Filter designed to restrict the generation of easy instances by combining structures from two representative NP-complete problems, SAT and Hamiltonian Cycle (HC). This topology is constructed using a Toroidal Binomial Lattice (TBL) and Modular Stride Encapsulation (MSE). The proposed method structurally restricts the public-key generation distribution so that generated instances share a common Topology Invariant. We combine the Equilibrium-SAT-based cryptosystem introduced on arXiv in 2025 with this topology-based key-generation method to propose a noise-free cryptosystem termed Topology-Induced Equilibrium-SAT-Based Post-Quantum Cryptography. The proposed algorithm is designed to establish computational asymmetry between public and private keys and between plaintexts and ciphertexts through different mathematical structures. It uses topology instead of noise to control the structural properties of the public-key generation distribution and provides exact decryption for correctly generated keys and ciphertexts. The proposed structure also offers potential extensions to cooperative decryption, hierarchical encryption, and homomorphic encryption.

</details>

### [Towards Post-Quantum Blockchain Migration: Benchmarking ML-DSA, FN-DSA, and SLH-DSA in Polkadot Substrate](https://arxiv.org/abs/2612.13109)
*Raman Singh, Hitesh Tewari* · `cs.CR` · arXiv:2612.13109v1 · relevance 0.14

- **In one sentence**: The paper integrates NIST-approved post-quantum signature schemes (ML-DSA, FN-DSA, SLH-DSA) into a Polkadot Substrate blockchain test node and benchmarks their performance under a burst of 1000 transactions in two consensus modes.
- **In plain words**: Today's blockchains check ownership of transactions with signatures built on math that a future quantum computer could break. This paper tests newer signature methods designed to resist such computers, by plugging them into a test version of a Polkadot blockchain and sending 1000 transactions through it. It reports which variants performed best within each of three NIST security levels.
- **Why it matters**: Moving blockchains to quantum-resistant signatures is a practical concern, and measured speed data from a running chain is more useful for planning than theory alone. The text does not say how these results would carry over to a live network with real traffic, so the findings should be read as results from a single test setup.
- **Background needed**: - Digital signatures prove that a transaction was authorized by the holder of a private key.
- Quantum computers could, in principle, break the classical signature math that most blockchains use today.
- NIST is the US standards body; it has approved post-quantum signature schemes ML-DSA, FN-DSA and SLH-DSA.
- Each scheme comes in variants with different key and signature sizes and different security levels (categories 1, 3 and 5, roughly comparable to AES-128, AES-192 and AES-256 strength).
- Polkadot Substrate is a framework for building blockchains; a "solochain" is a single standalone chain built with it.
- "Instant seal" is a test mode that produces blocks immediately, while the standard consensus mode follows the chain's normal block production rules.
- Subxt is a client library used to send transactions to a Substrate node. · level: intermediate

<details><summary>Original abstract</summary>

The advancement of post-quantum cryptography and the release of NIST-approved post-quantum digital signature algorithms are supporting the post-quantum migration. Blockchain technology currently relies on classical signature algorithms for transaction signing and validation, which makes blockchain technology vulnerable to post-quantum attacks. In this research, all variants of NIST-approved algorithms such as ML-DSA, FN-DSA and SLH-DSA are integrated into the Polkadot Substrate blockchain and investigated for their suitability. These variants are integrated into Polkadot-SDK as well as the Solochain template. The Subxt library was also modified to include signers based on all variants. A burst of 1000 transactions was submitted to the running modified Solochain using a custom Subxt client. Various performance parameters were recorded for the running Solochain node in two modes: instant seal and the standard consensus mechanism. The result analysis shows that FN-DSA-512 performed best under NIST security category 1 variants, ML-DSA-65 among NIST security category 3 variants and FN-DSA-1024 among NIST security category 5 variants.

</details>

## Algorithms and complexity

### [The Encoding Complexity of Two Dimensional Range Minimum Data Structures](https://arxiv.org/abs/2612.13388)
*Gerth St{\o}lting Brodal, Andrej Brodnik, Pooya Davoodi* · `cs.DS` · arXiv:2612.13388v1 · relevance 0.20

- **In one sentence**: The paper settles the space needed for encoding data structures answering two-dimensional range minimum queries on non-square m×n matrices, showing an O(mn lg m)-bit upper bound that matches the known lower bound.
- **In plain words**: The paper studies how much storage is needed to answer questions about the smallest value in any rectangular region of a grid of numbers. The twist is that the answering side never sees the original grid, so everything needed must be packed into the stored structure ahead of time. The authors show a way to do this using about mn·lg m bits, which matches a previously known lower bound on the storage required.
- **Why it matters**: It closes a gap that had been open for non-square matrices, so the space needed is now known exactly up to constant factors. The text does not discuss applications beyond this theoretical question, so any wider relevance is unclear from the text alone.
- **Background needed**: - Range minimum query: given a region of a table, return the position of its smallest entry.
- Preprocessing and encoding: the data is processed once into a stored structure; an encoding structure must answer queries without access to the original data.
- Space measured in bits; lg means base-2 logarithm.
- Upper bound (an algorithm using at most this much space) versus lower bound (proof that no method can use less); a match between them means the bound is tight.
- Big-O notation describes growth rate up to constant factors. · level: research-level

<details><summary>Original abstract</summary>

In the two-dimensional range minimum query problem an input matrix $M$ of dimension $m \times n$, $m\leq n$, has to be preprocessed into a data structure such that given a query rectangle within the matrix, the index of a minimum value within the query range can be reported. We consider the space complexity of the encoding variant of the problem, where queries have access to the constructed data structure but cannot access the input matrix $M$, i.e., all information must be encoded in the data structure. Previously it was known how to solve the problem with space $O(mn\cdot\min\{m,\lg n\})$ bits (and with constant query time), but the best lower bound was $\Omega(mn\lg m)$ bits, i.e., leaving a gap between the upper and lower bounds for non-quadratic matrices. We show that this space lower bound is optimal for all values of $m$ and $n$, $m\leq n$, by presenting an encoding data structure using $O(mn\lg m)$ bits. Queries in the worst-case have to read the whole encoding to determine the answer to a query.

</details>

### [After ETH: Subexponential Parameterized Algorithms for Undirected Paths and Cycles](https://arxiv.org/abs/2612.13406)
*Ajaykrishnan E S, Daniel Lokshtanov, Saket Saurabh et al.* · `cs.DS` · arXiv:2612.13406v1 · relevance 0.19

- **In one sentence**: The paper gives a randomized algorithm for finding a simple path on k vertices in undirected graphs that runs in 2^{O(k log log k/(log k)^{1/4})} n^{O(1)} time, which is subexponential in k, and shows that a deterministic Directed k-Path algorithm beating 2^{k/s(k)} for an unbounded function s would imply FPT = W[1].
- **In plain words**: The paper studies a classic puzzle: given a network of points joined by links, is there a route that visits exactly k different points without repeating any? The authors show that, for undirected networks (where links go both ways), this can be solved randomly in a running time that grows a bit more slowly than the usual exponential blow-up in k. They also argue that a similar speedup for directed networks, done deterministically, would have a surprising consequence for complexity theory.
- **Why it matters**: It addresses whether the exponential cost in the path length k can be made subexponential, which is an open question in parameterized algorithms. The conditional result for directed graphs suggests that the obstacle is tied to major unresolved questions about FPT versus W[1], though the text does not spell out the wider implications.
- **Background needed**: - Graph: vertices (points) joined by edges (links); undirected means edges go both ways, directed means one way.
- Simple path: a route that does not revisit any vertex; k-Path asks for one with k vertices.
- Parameterized algorithm: running time is measured separately in the size of the input (n) and a parameter (k), so the cost of k can be isolated.
- Exponential vs. subexponential: 2^k grows explosively in k; 2^{o(k)} grows more slowly than any constant multiple of k in the exponent.
- Randomized vs. deterministic: randomized algorithms may err with small probability or use random choices; deterministic ones do not.
- Hamiltonian Path: the special case k = n, visiting every vertex.
- FPT vs. W[1]: complexity classes in parameterized complexity; FPT = W[1] would collapse a widely believed separation. · level: research-level

<details><summary>Original abstract</summary>

Finding a simple path on $k$ vertices in an $n$-vertex graph is a classical problem in parameterized algorithms. For undirected graphs, Bj\"orklund, Husfeldt, Kaski, and Koivisto gave a randomized algorithm running in $1.66^k n^{O(1)}$ time. For directed graphs, Williams gave a randomized algorithm running in $2^k n^{O(1)}$ time, and Nederlof gave a deterministic algorithm running in $2^{k+o(k)}n^{O(1)}$ time. When $k=n$, the problem is Hamiltonian Path. Recent algorithms for counting satisfying assignments of fixed-width CNF formulas yield a $2^{o(n)}$-time algorithm for Hamiltonian Path, even on directed graphs. Does $k$-Path admit a $2^{o(k)}n^{O(1)}$-time algorithm when $k$ can be much smaller than $n$? We give a randomized algorithm that finds a simple path on $k$ vertices in an undirected graph in $2^{O(k\log\log k/(\log k)^{1/4})}n^{O(1)}$ time. Furthermore, we show that a deterministic algorithm for Directed $k$-Path running in $2^{k/s(k)}n^{O(1)}$ time for some computable, nondecreasing, unbounded function $s\colon\mathbb N\to\mathbb N_{\ge1}$ would imply $\mathsf{FPT}=\mathsf{W}[1]$.

</details>

## Programming languages and formal methods

### [Measuring the Mistakes: Evaluating Code Hallucinations in LLMs](https://arxiv.org/abs/2612.12651)
*Ishan Kavathekar, Sriharini Margapuri, Kritin Maddireddy et al.* · `cs.SE` · arXiv:2612.12651v1 · relevance 0.14

- **In one sentence**: A systematic study of "code hallucinations" (plausible-looking but wrong code) by LLMs across four coding tasks (generation, debugging, refactoring, editing) and three languages (Python, C++, Java), introducing a task- and language-agnostic reliability metric, the Code Reliability Index (CRI).
- **In plain words**: Large language models are now used to write and modify software, but they sometimes produce code that looks like it works yet does not do what the user asked. This paper examines how often this happens across four kinds of programming jobs and three popular languages. It reports that logic errors make up most of the failures, reaching rates as high as 76.4%, while other error types occur at rates of at most 20%.
- **Why it matters**: As AI coding tools become common in everyday software work, knowing which kinds of mistakes they make and how often matters for anyone relying on them. The authors' conclusion is that these models are not yet reliable enough for critical tasks, though the text does not show how broadly the findings generalize beyond the models and tasks tested.
- **Background needed**: - LLM (large language model): an AI system trained on large amounts of text, here including code, that generates responses.
- Code hallucination: output that looks functional but deviates from the user's intended requirement.
- Code generation vs. debugging, refactoring, editing: writing new code from a description, finding and fixing bugs, restructuring code without changing its behavior, and making targeted changes to existing code.
- Logic hallucination: code that runs but computes the wrong result.
- Metric: a numerical score; the CRI is proposed as one such score for reliability.
- The text is a summary-level abstract; full experimental details, models tested, and metric definition are not included here. · level: intermediate

<details><summary>Original abstract</summary>

Large Language Models (LLMs) have shown strong capabilities in generating code from natural language, leading to their widespread adoption in modern software development through tools such as GitHub Copilot, Cursor, and Codex. However, these models are prone to generating code that often appears functional but deviates from the user's intended requirement, a phenomenon known as code hallucination. Previous works on code hallucination have primarily examined code generation tasks, leaving other coding tasks underexplored. In this work, we conduct a systematic study of code hallucinations across four coding tasks, including code generation, debugging, refactoring, and editing. Furthermore, to analyze model behavior across programming languages, we study hallucinations in three widely adopted languages used in real-world systems: Python, C++, and Java. Finally, we introduce the Code Reliability Index (CRI), a task-agnostic and language-agnostic metric designed to quantify hallucination severity and code quality to assist practitioners in assessing the reliability of LLMs. Our results reveal that logic hallucinations constitute the majority of failures across tasks, reaching rates as high as 76.4%, while other hallucination types occur at rates of at most 20%. These findings suggest that, despite the widespread integration of LLMs into software development workflows, they remain insufficiently reliable for critical coding tasks, highlighting the need for robust mitigation strategies.

</details>

### [Spec2Repo: Benchmarking Coding Agents on Software Generation from Behavioral Specifications](https://arxiv.org/abs/2612.13254)
*Chuan Xiao, Zhengbo Jiao, Yiming Cheng et al.* · `cs.SE` · arXiv:2612.13254v2 · relevance 0.14

- **In one sentence**: Spec2Repo is a benchmark of 150 multi-language software-generation tasks in which coding agents build a repository from a behavioral specification and an empty workspace, graded by 16,597 unit tests through each submission's public interface.
- **In plain words**: The paper asks whether AI coding assistants can build a whole small software project from a written description of how it should behave, starting from an empty folder and making their own design choices. The authors built a test set of 150 such tasks across five programming languages and ran six leading models in two agent setups. The best model completed 73.2% of the individual capabilities, but only 8.7% of whole problems were fully solved.
- **Why it matters**: It matters because most existing tests hand the model the file layout or function signatures, or compare against one reference answer, which makes realistic from-scratch project work hard to measure. The gap between capability-level and whole-problem success suggests that partial correctness is common, though the text does not establish how this carries over to real-world development.
- **Background needed**: - A "coding agent" is an AI system that writes, runs, and revises code on its own, often inside a scaffold (a wrapper that gives the model tools and a loop).
- A "benchmark" is a standard set of tasks used to compare systems.
- "Unit tests" are small automated checks that confirm a piece of code behaves as expected.
- A "public interface" is the part of a program other code can call, such as its functions or classes.
- A "behavioral specification" describes what the software should do, not how to structure it.
- "Functional completion rate" here means the share of capabilities (groups of related behaviors) that pass all their tests.
- The paper reports that agents often stop once their own tests pass, even when the code is still wrong, because the tests were written from the same reading of the spec as the code. · level: intermediate

<details><summary>Original abstract</summary>

Coding agents are increasingly expected to build software from scratch, working from a natural language description of the program and making every design decision themselves. A benchmark in this setting should leave the design to the agent and use unit tests to check the correctness of the code. Existing benchmarks for code generation at the repository level include the module layout or the function signature and types in the input document, or check the correctness of a submission against a reference solution. We introduce Spec2Repo to evaluate the ability of language models to generate code for a software repository across 150 tasks in five programming languages from a behavioral specification and an empty workspace. The test suite contains a total of 16,597 test cases to verify the correctness of a submission through the declared public interface alone, checking requirements individually and across components. Grouping the test cases into the 1,962 capabilities in the dataset, we measure model performance on the benchmark using the functional completion rate (FCR), the fraction of capabilities that pass all test cases. A large-scale evaluation of six frontier language models on Spec2Repo tests each model under two agent scaffolds. The best-performing model is able to solve 73.2% of the capabilities in the dataset and resolves only 8.7% of the problems. Our results show that models miss only one or two behaviors of a capability at the hand-offs between components, where in most cases the code for the requirement exists in the submission but is wrong. Agents check the correctness of the generated code using unit tests written from the same reading of the specification as the implementation, so they stop once they pass the unit tests and not when the generated code is correct.

</details>

## Systems and networking

### [Optimizing Compression of OS Images](https://arxiv.org/abs/2612.12894)
*Pinki Pinki, Prathamesh Dubey, Raja Reddy et al.* · `cs.DC` · arXiv:2612.12894v1 · relevance 0.20

- **In one sentence**: An empirical study of how chunk size and compression level affect time, compression ratio, CPU and memory use when compressing cloud VM operating-system images, with and without user data.
- **In plain words**: Cloud providers that host virtual machines (software computers running an operating system) need to back them up, and that is expensive in computing resources. This paper splits OS images into chunks, compresses each chunk separately, and tests how the chunk size and the compression strength affect speed, how much space is saved, and the CPU and memory used. The authors report that a 16 MB chunk size with compression levels 10 to 15 gave the most balanced results across the measures they tested.
- **Why it matters**: Backup costs in cloud hosting add up at scale, so tuning these settings could matter to operators, though the text does not quantify any savings. It is a fairly narrow engineering tuning study, and its findings may not carry over to other systems or workloads.
- **Background needed**: - Virtual machine (VM): a software computer running inside a physical server in the cloud.
- Operating system (OS) image: a saved copy of the full system software used to start a VM.
- Compression: shrinking data so it takes less storage and transfer space; it costs CPU time and memory to do.
- Chunk size: the amount of data compressed at one time; larger chunks can compress better but use more memory.
- Compression level: a setting trading speed and resource use against how small the output gets.
- Compression ratio: original size divided by compressed size; higher means smaller output. · level: intermediate

<details><summary>Original abstract</summary>

We host virtual machines (VMs) that run operating systems in the cloud. Backing up VMs in the cloud is resource intensive. We can break up the Operating System (OS) into chunks and compress them individually. The other parameter is the compression level of the compression algorithm. The question of selecting the size of the chunks and the compression level in the context of compression of the operating system is novel. We evaluate data compression techniques across operating systems of three sizes, by comparing the effect of chunk size and compression level, both with and without user data. The chunk size is the unit of data that is compressed at a time by the compression algorithm. The evaluation metrics are the time taken, compression ratio, CPU utilization, and memory usage for varying chunk sizes and compression levels. Our findings highlight the importance of balancing these factors based on system constraints and application priorities. We find that a 16MB chunk size combined with compression levels 10-15 offers the most balanced performance in all metrics. When compression speed and ratio are prioritized, we have to expend a lot more CPU and memory. The presence of user data further improves the compression ratio, but leads to increased computational overhead, particularly for large operating systems with smaller chunk sizes.

</details>

### [Optimizing in the Cloud Compression of Files](https://arxiv.org/abs/2612.12904)
*Pinki Pinki, Manthan Kuber, Omkar Patil et al.* · `cs.DC` · arXiv:2612.12904v1 · relevance 0.12

- **In one sentence**: The paper studies how to choose compression levels and Amazon EC2 instance types to balance compression ratio, compression time, and cost for cloud-stored files.
- **In plain words**: Storing and moving large amounts of data in the cloud costs money and takes time, so files are often squeezed into smaller sizes first. This paper looks at how strongly to compress files and which rented cloud computer to run the squeezing on, to find a good trade-off between size savings, waiting time, and price. The authors report an exhaustive analysis over files of different sizes and types and describe a "golden mean" setting that balances these factors.
- **Why it matters**: Cloud storage and compute bills scale with data volume, so practical guidance on compression settings could matter to anyone running data pipelines. The text gives no concrete numbers, so how general or large the savings are cannot be judged from this summary alone.
- **Background needed**: - Compression: shrinking a file so it takes less space; tools usually offer adjustable levels, where higher levels give smaller files but take longer.
- Compression ratio: original size divided by compressed size (or the reverse convention); higher means more shrinkage.
- Amazon EC2: Amazon's rentable virtual computers, sold in types with different processing power and price.
- Trade-off: improving one factor (e.g., size) often worsens another (e.g., time or cost).
- The text does not specify the compression tools, file types, instance types, or measured results. · level: intermediate

<details><summary>Original abstract</summary>

In the era of cloud computing, efficient file compression is essential for optimizing storage space, reducing latency, and improving cost efficiency. Managing and optimizing cloud resources through effective compression techniques is crucial with the ever-growing volumes of data being generated and stored in the cloud. This study aims to optimize the data compression process by balancing the compression ratio, compression time, and associated costs, considering various compression levels and types of Amazon EC2 instances. The higher the compression ratio, the smaller the compressed data size compared to the uncompressed one. The lower the compression time, the lesser the delay. The lower the cost, the better the savings. Through an exhaustive analysis of files of different sizes and extensions, we present a comprehensive trade-off between compression levels, latency, and EC2 instances. We identify a "golden mean" regarding the compression level and the selection of the EC2 instance, achieving an optimal balance between the compression ratio, time, and cost. This golden mean is the key for efficient compression processes, optimizing storage, latency, and cost. Our findings emphasize the importance of selecting the appropriate compression level and instance type to minimize cost, reduce compression time, and maximize the compression ratio.

</details>

## Human-computer interaction

### [Application Papers in the Age of AI: Towards Greater Impact in the Domain Sciences](https://arxiv.org/abs/2612.12247)
*Haichao Miao, Shusen Liu, Peer-Timo Bremer* · `cs.HC` · arXiv:2612.12247v1 · relevance 0.08

- **In one sentence**: This paper proposes "Application Cards" (AppCards), a two-part document format for visualization application research that pairs a human-readable summary with a machine-readable specification so that other researchers and AI agents can reproduce and adapt a domain-specific tool.
- **In plain words**: Papers that show how visualization tools solve problems in other scientific fields take a lot of effort to write and often reach few people outside visualization research. The authors propose a companion format: a plain summary of the problem, the design choices and limits, plus a detailed spec listing requirements, dependencies, failed attempts and checks so others can rebuild the tool. They illustrate the idea with one tool for inspecting coil assemblies from photogrammetry (3D photo-based measurement), and report that an AI system reproduced the original workflow more faithfully from the spec than from the paper alone.
- **Why it matters**: The proposal targets a real gap: application papers are costly to produce and may have limited uptake in the domains they serve, and the authors suggest tracking reuse and downloads instead of one-off user studies. It is a proposal with a single illustrative case, and the text gives no broader evidence yet that AppCards would increase impact or that the AI comparison generalizes.
- **Background needed**: - Visualization (VIS) research designs graphical tools for making data understandable.
- An "application paper" describes a tool built for a specific scientific problem, rather than a general technique.
- Reproduction means another group can rebuild and get the same results from the write-up.
- Photogrammetry reconstructs 3D shapes from overlapping photographs.
- AI agents are software systems that can carry out multi-step tasks from written instructions; here, the model "Astra 6" is tested on reproducing the tool.
- Hugging Face is a public platform for sharing machine learning models and datasets; the paper suggests similar hosting for AppCards.
- Citation counts are a common, imperfect measure of how much a paper is used. · level: intermediate

<details><summary>Original abstract</summary>

VIS application papers demonstrate the relevance of visualization research beyond the VIS community. Yet learning the domain problem, developing a bespoke solution, and preparing the manuscript make these papers labor intensive, and citation counts suggest their reach within the application domain remains limited. We propose Application Cards (AppCards) to extend the scientific impact of visualization application research. Each AppCard pairs a Human-Focused Summary with an Agent-Ready Specification. The summary outlines the domain problem, design rationale, chosen solution, and limitations. The specification records requirements, assumptions, dependencies, failed alternatives, and verification procedures to support reproduction and adaptation. We envision both documents being reviewed, published, and cited, then hosted on platforms such as Hugging Face or a community-maintained AppCard Hub. These platforms would support discovery and adaptation and track usage, reuse, and community engagement as ongoing indicators of utility in place of a confirmatory user study of a fixed interface. With AI-assisted development and writing, AppCards could help researchers develop more solutions, extend their downstream impact, and devote more effort to advancing science. We illustrate the proposal with an AppCard for a tool that supports photogrammetric inspection of cylindrical coil assemblies. We are pursuing deployment with domain experts. Given the same coil dataset, Astra 6 reproduced the original tool's inspection workflow more faithfully from the Agent-Ready Specification alone than from the application paper alone.

</details>

### [Artists' Strategies to Circumvent Representational Biases and Censorship in Text-to-Image Generation](https://arxiv.org/abs/2612.12955)
*Mijntje de Groote, Piera Riccio* · `cs.HC` · arXiv:2612.12955v1 · relevance 0.06

- **In one sentence**: A qualitative user study of 10 artists using Stable Diffusion 3 finds they face persistent representational biases in text-to-image generation and describe the mitigation strategies and extra labor needed to work around them.
- **In plain words**: This paper looks at what happens when artists try to create pictures of people with an AI image generator that turns text descriptions into images. The researchers watched 10 artists work with Stable Diffusion 3, asked them questions before and after, and had them think out loud while they worked. The artists ran into stereotypes, overly polished looks, over-sexualized depictions, and a default toward white and Western appearances, and they worked around these with tactics such as negative prompts, careful wording, and many rounds of trial and error.
- **Why it matters**: It documents how bias in image generators affects working creators in practice, not just in benchmark tests, and it argues that fixing one bias can create another ("secondary biases"). The text does not say how widely these findings apply beyond these 10 artists and one tool, so the scope should be read cautiously.
- **Background needed**: - Text-to-image (T2I) model: an AI system that generates pictures from a written description (prompt).
- Representational bias: when a system consistently portrays some groups or identities in stereotyped, narrow, or skewed ways.
- Negative prompt / negative constraint: text telling the model what to leave out of the image.
- Qualitative, user-centered study: a small-sample research method based on observing people and interviewing them, rather than measuring large datasets.
- Think-aloud protocol: participants narrate their thoughts while doing a task, which reveals their reasoning.
- Human-computer interaction (HCI): the field that studies how people use and experience computing systems. · level: introductory

<details><summary>Original abstract</summary>

As generative Text-to-Image (T2I) models become prevalent in creative workflows, users increasingly encounter systemic representational biases. This study investigates the lived experiences of artists interacting with these systems, focusing on how they navigate and circumvent these biases when attempting to depict complex human identities. We employ a qualitative, user-centered methodology with 10 artists. The sessions included using Stable Diffusion 3, integrating pre-task questionnaires, a Think-Aloud protocol, and post-task interviews. The findings highlight prominent representational challenges in the considered tool, including persistent stereotyping, commercialized perfection, hyper-sexualization and a white and Western default. To overcome these limitations, various mitigation strategies were employed by the interviewed artists, such as using "negative constraints", linguistic workarounds, self-censorship, prompt specification and extensive trial and error. Notably, the study identifies the emergence of "secondary biases", where the mitigation of one stereotype triggers a new one. Ultimately, this research demonstrates that circumventing representational biases demands significant added labor from the user, highlighting how the biased assumptions of models act as barriers to, rather than facilitators of, human-AI co-creativity.

</details>

## Information theory

### [New Results on Codes Derived from $n$ vs. the Rest-Type Binary Classifiers Used for ECOC Methods](https://arxiv.org/abs/2612.13037)
*Shigeichi Hirasawa, Gendo Kumoi, Hideki Yagi et al.* · `cs.IT` · arXiv:2612.13037v1 · relevance 0.16

- **In one sentence**: Constructs and analyzes nonlinear, equidistant, mostly constant-weight codes (called nvR codes) from "n vs. the rest" binary classifiers for M-class ECOC, including concatenation across n and a minimum-distance optimality claim for a family of them.
- **In plain words**: Computer systems that must sort items into many categories often break the job into many yes/no questions, and a code table decides which questions each category answers. This paper studies one family of such tables, built from questions of the form "is it class n, or one of the rest?" It gives a recursive way to build the tables and reports their structural properties and error-tolerance.
- **Why it matters**: The work sits in coding theory and matters for error-correcting output codes, a method for multi-class machine learning. The text claims a family of these codes maximizes minimum distance among valid tables of the same size, but the summary does not show the proofs or comparisons, so the strength of the performance claims is hard to judge from this text alone.
- **Background needed**: - Error-correcting code: a set of codewords (rows of a table) whose differences let you detect and fix errors.
- Codeword table (M x N): M classes as rows, N binary classifiers as columns; each row is a class's code.
- ECOC: a machine-learning method that trains one yes/no classifier per column and assigns a class by the nearest codeword.
- n vs. the rest: a classifier that separates a group of n classes from all others.
- Minimum distance: the smallest number of positions where two codewords differ; larger means more error tolerance.
- Equidistant: every pair of codewords differs in the same number of positions.
- Constant-weight: every codeword has the same number of 1s.
- Nonlinear: the codewords are not closed under bitwise addition, unlike linear codes. · level: research-level

<details><summary>Original abstract</summary>

Consider a method to solve the $M$-value ($M \ge 3$) classification problem by introducing the concept of error-correcting codes, known as the ECOC (Error-Correcting Output Codes) method using $N$ binary $n$ vs. the Rest-type classifiers. Codes obtained utilizing an $M \times N$ codeword table are called $n$vR codes. We give a recursive construction of their codeword tables and show that the resulting codes are nonlinear, equidistant, and constant-weight except when $n = M/2$ ($M$: even). We further show that concatenating the codeword tables of $n$vR codes for distinct $n$ preserves these properties as well as the validity for ECOC, and that a family of the resulting codes maximizes the minimum distance among all valid codeword tables of the same size. We evaluated the properties of these codes, in particular their minimum distance and asymptotic distance properties, and found that the $n$vR codes have many interesting properties. We conclude that they have excellent performance.

</details>

### [Ultra-Low-Rate Semantic Text Compression with Anchored Language Models](https://arxiv.org/abs/2612.12197)
*Jinheng Zhang, Tara Javidi, Shirin Saeedi Bidokhti* · `cs.IT` · arXiv:2612.12197v1 · relevance 0.11

- **In one sentence**: The paper proposes ACSLM, a two-stage semantic text compression scheme that sends a few anchor tokens to condition a shared masked language model, then selects a shared-randomness candidate reconstruction via an entropy-coded index, evaluated on WikiText and Europarl with embedding cosine similarity and bidirectional entailment.
- **In plain words**: This paper looks at how to send the meaning of a sentence using very few bits, without needing the exact wording to arrive intact. The sender first transmits a handful of key words and where they belong, and both sides use a shared text-generating model to build the same set of candidate sentences. The sender then only needs to name which candidate best matches the original in meaning, and the authors report that this improves meaning preservation at the lowest data rates compared with existing methods.
- **Why it matters**: Compressing for meaning rather than exact wording is a different goal from classic lossless or lossy coding, and it may matter for low-bandwidth communication and semantic communication research. The text gives only the abstract, so the size of the gains and how well they hold beyond the two corpora tested are not clear from it.
- **Background needed**: - Rate: average number of bits sent per sentence or word; "ultra-low rate" means very few bits.
- Semantic compression: the receiver must recover the meaning, not the exact text.
- Channel simulation: a method where sender and receiver share random numbers so the sender can point to a sample drawn from a target distribution by sending only its index.
- Shared randomness: both sides generate the same random candidates from a common seed.
- Masked language model: a neural network that predicts hidden words from surrounding context.
- Entropy coding: compressing the index so frequently chosen candidates cost fewer bits.
- Cosine similarity on embeddings: compares sentence meaning vectors; bidirectional entailment checks whether each sentence logically implies the other. · level: research-level

<details><summary>Original abstract</summary>

We study semantic text compression in the ultra-low-rate regime, where the decoder need not reproduce the source sentence exactly but should preserve its meaning under a semantic similarity measure. We propose Anchored Channel Simulation with Language Models (ACSLM), a two-stage compression scheme that extracts a compact anchor description for shared candidate reconstructions generation. The encoder first transmits selected anchor tokens and their positions, which condition a shared masked language model and concentrate the candidate-generation distribution around the semantic neighborhood of the source sentence. The encoder and decoder then generate a common finite pool of candidate reconstructions using shared randomness, and the encoder transmits an entropy-coded index identifying the candidate that best balances a tradeoff between rate and similarity. We evaluate the resulting rate--semantic-quality tradeoffs on WikiText and European Parliament corpora using embedding-based cosine similarity and bidirectional entailment as semantic quality metrics. Our results show that ACSLM substantially improves semantic quality especially at the ultra-low-rate regime compared with existing works.

</details>

## High-energy theory and gravity

### [Dipole-dipole scattering at high energies: An overview](https://arxiv.org/abs/2612.12577)
*Carlos Contreras, Jos\'e Garrido* · `hep-ph` · arXiv:2612.12577v1 · relevance 0.19

- **In one sentence**: An overview of elastic dipole-dipole scattering in QCD at high energies, covering saturation effects in the wave functions, progress toward a Pomeron-loop-inclusive scattering amplitude, and implications for single and double diffraction.
- **In plain words**: This is a review-style overview of how two tiny colour-charged particle pairs, called dipoles, scatter off each other when collision energies are very high. The author sets out three aims: give an intuitive picture of what happens when the particles become densely packed, report recent theoretical progress on calculating the scattering strength including a effect called Pomeron loops, and discuss what this means for diffractive processes, where particles scatter without breaking apart.
- **Why it matters**: The text positions this as a survey of recent theory rather than a new measurement, so its main value is as a guide to the state of the field. It may matter for interpreting high-energy collisions in particle accelerators, but the text does not itself report specific results or comparisons with data.
- **Background needed**: - QCD (quantum chromodynamics): the theory of the strong force that binds quarks and gluons inside protons and neutrons.
- Dipole: in this framework, a simplified picture of a fast-moving particle as a quark-antiquark pair (a colour "dipole") whose size matters.
- Parton saturation: at very high energy, gluons multiply so densely that they start to overlap and limit further growth.
- Pomeron: a theoretical object describing the exchange of many gluons that carries the strong interaction at high energy; "Pomeron loops" are corrections where these exchanges branch and recombine.
- Diffraction: scattering in which the colliding particles survive or only partly break apart, leaving a gap in the outgoing particles.
- Scattering amplitude: the quantity from which the probability of a given scattering outcome is calculated. · level: research-level

<details><summary>Original abstract</summary>

In this contribution, we give an overview of elastic dipole-dipole scattering in QCD at high energies. The main goals of this contribution are threefold: (i)~to discuss an intuitive picture of dipole-dipole scattering at high energy, when parton saturation effects become important in both the projectile and target dipole wave functions; (ii)~to report on the theoretical progress that has been made in recent years in high-energy QCD toward calculating the dipole-dipole scattering amplitude including Pomeron loop effects; and (iii)~to discuss the implications of this amplitude for other high-energy processes, such as single and double diffraction.

</details>

### [Nonlinear Quasinormal Modes of Kerr Black Holes](https://arxiv.org/abs/2612.13626)
*Neev Khera, Huan Yang* · `gr-qc` · arXiv:2612.13626v1 · relevance 0.19

- **In one sentence**: The paper develops a perturbative framework that predicts driven nonlinear quasinormal-mode amplitudes of Kerr black holes from parent linear mode amplitudes and mass- and spin-dependent coupling coefficients, applied to third order including remnant mass and spin change.
- **In plain words**: When two black holes merge, the newly formed black hole "rings" like a struck bell, giving off gravitational waves at a set of characteristic frequencies. This paper looks at the weaker extra signals that arise because the ringing waves interact with each other, and it sets up a calculation method for predicting their strength. The authors apply the method to third order, including how the new black hole's changing mass and spin feed back into the waves it emits.
- **Why it matters**: Current ringdown models are mostly built on linear behaviour, and nonlinear effects matter more as models are extended toward the moment of merger, so predicting these extra signals may help future gravitational-wave analyses. The text does not report how large these effects are in practice or compare them with observations, so its practical impact is uncertain from this summary alone.
- **Background needed**: - Black hole merger: two black holes combine into one, which then settles down by emitting gravitational waves (ripples in spacetime).
- Ringdown: the final settling phase, modelled as a sum of decaying tones called quasinormal modes, each with a frequency and a decay rate.
- Linear vs nonlinear: linear models treat each tone as independent; nonlinear effects are the small extra signals created when tones interact.
- Kerr black hole: a rotating black hole, described by its mass and spin.
- Perturbation theory: an approximation method that computes small corrections order by order (first, second, third order), where each order adds a smaller correction.
- Coupling coefficient: a number saying how strongly one mode feeds another.
- Backreaction: the effect of the emitted radiation changing the black hole's own mass and spin. · level: research-level

<details><summary>Original abstract</summary>

Nonlinear effects of a black hole ringdown become important as ringdown models are extended towards the merger. We develop a perturbative framework for computing nonlinear quasinormal-mode amplitudes of Kerr black holes. The framework predicts each driven nonlinear quasinormal mode amplitude from first principles as a product of the parent linear mode amplitudes and coupling coefficients determined by the mass and spin of the remnant black hole. We apply this framework to third order to compute modes that include the backreaction of the changing mass and spin of the remnant black hole onto the gravitational radiation.

</details>

## Statistical physics

### [Flocking and non-reciprocity from the semiclassical limit of monitored quantum systems](https://arxiv.org/abs/2612.11919)
*Sumilan Banerjee* · `cond-mat.stat-mech` · arXiv:2612.11919v1 · relevance 0.18

- **In one sentence**: The paper proposes that active-matter models (self-propelled particles with alignment and non-reciprocal couplings) can be derived from continuously monitored quantum particles in a semiclassical limit, using a Schwinger-Keldysh formulation, and notes that finite-range detectors yield geometric Brownian motion with heavy-tailed momentum statistics while preserving the flocking transition.
- **In plain words**: Active matter is groups of self-driven units, such as bacteria or bird flocks, whose collective behaviour is usually modelled with assumed rules rather than derived from basic physics. This paper argues that such models can instead arise from quantum particles that are repeatedly, weakly measured, with the measurement results feeding back into how they move. In a suitable large-scale limit, the authors report that the measurement record follows a classical path and the measurement's effects act like random noise.
- **Why it matters**: If the derivation holds, it offers a microscopic, quantum-based route to flocking and non-reciprocal interactions, and it links these ideas to the stochastic process behind the Black-Scholes asset-pricing model. The text alone does not show how general or experimentally accessible the mapping is, so its significance should be judged after checking the full derivations.
- **Background needed**: - Active matter: many self-propelled units that consume energy and show collective motion, such as flocks and swarms.
- Flocking transition: a sudden onset of coordinated, aligned motion as density or noise changes.
- Non-reciprocal interaction: unit A is affected by B differently from how B is affected by A.
- Weak quantum measurement: measuring a system gently and continuously, so it is disturbed only slightly while yielding a noisy record of its state.
- Measurement back-action: the disturbance a measurement causes to the system being measured.
- Schwinger-Keldysh formalism: a standard tool for tracking quantum systems evolving forward and backward in time, used for open or monitored systems.
- Geometric Brownian motion: a random process where changes are proportional to the current value, used to model prices; its randomness is multiplicative.
- Heavy-tailed statistics: rare, large values occur more often than in a bell-curve distribution. · level: research-level

<details><summary>Original abstract</summary>

Active matters are assemblies of self-driven units from bacteria to bird flocks that exhibit collective phenomena forbidden in equilibrium, such as flocking phase transitions and non-reciprocal phase interactions. However, given the macroscopic nature of the constituents, their theoretical descriptions have to rely on phenomenological mechanisms of self-propulsion, alignment and non-reciprocal couplings in classical stochastic equations, rather than derived from microscopic dynamics. Here we show that paradigmatic active-matter models can emerge from the most basic ingredients of quantum mechanics, namely unitary evolution interspersed with weak measurements and outcome-dependent feedback. Using a Schwinger-Keldysh formulation of continuously monitored quantum particles, we find that, in a suitable semiclassical limit, the measurement record locks onto the classical trajectory, measurement back-action becomes stochastic noise, and quasi-local feedback generates self-propulsion, alignment and engineered non-reciprocal interactions. We thereby derive active Brownian, Vicsek-type, non-reciprocal XY and velocity-alignment dynamics from monitored quantum dipoles, rotors and particles. Moreover, we show that finite-range detectors naturally produce multiplicative noise leading to geometric Brownian motion, the process underlying the Black--Scholes model of asset prices, with heavy-tailed momentum statistics while leaving the flocking transition intact. Our results establish quantum monitoring as a microscopic route to active matter and reveal an unexpected bridge between quantum measurement, active matter and stochastic finance.

</details>

### [Ordering of two dimensional random-site Coulomb glass model at zero temperature](https://arxiv.org/abs/2612.13297)
*Narendra Chhetri, Vikas Malik* · `cond-mat.dis-nn` · arXiv:2612.13297v1 · relevance 0.17

- **In one sentence**: A Monte Carlo and cluster-flipping study of the two-dimensional random-site Coulomb glass at zero temperature, reporting finite-size-scaling critical exponents and a critical disorder of about 0.490 for an antiferromagnetic-to-disordered transition.
- **In plain words**: This paper looks at a model of charged particles sitting on a flat grid of sites, where the site energies are randomly scrambled, and asks whether the system settles into an ordered pattern when cooled to the lowest possible energy. The authors simulated the system on a computer, relaxed it toward its lowest-energy arrangement, and then used a standard size-scaling analysis to estimate critical exponents. They report an ordered (antiferromagnetic-like) pattern when disorder is below a critical value of about 0.490, but they say it is not clear whether the transition to the disordered phase is of a sharp or a gradual kind.
- **Why it matters**: The question of whether disordered electron systems such as Coulomb glasses have a true phase transition at zero temperature bears on how glassy electronic materials behave at low temperature. The text does not show how robust these numbers are, and the authors themselves leave the order of the transition unresolved, so the result should be read as a provisional simulation estimate.
- **Background needed**: - Coulomb glass: a disordered set of localized charges that interact through long-range Coulomb repulsion, used to model electrons in doped semiconductors.
- Zero temperature: the lowest-energy (ground) state, where thermal noise is absent and the system is in its most stable arrangement.
- Phase transition: an abrupt or continuous change in the collective state of a system, such as ice melting into water, here between ordered and disordered charge patterns.
- Critical exponents: numbers describing how quantities such as order and correlation length grow or shrink near a transition.
- Finite-size scaling: a method that infers behaviour in an infinitely large system from simulations of several finite sizes.
- Antiferromagnetic ordering: a pattern in which neighbouring sites alternate, here in terms of occupied and empty sites.
- Monte Carlo simulation: computer sampling of random configurations to estimate average behaviour. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study the possibility of phase transition for the two dimensional Coulomb glass random site model at zero temperature. The system was annealed to the minimum energy state using the Monte Carlo simulation. Further, the energy states were minimized using the cluster flipping. At disorder less than the critical disorder, the ground state has antiferromagnetic ordering. Finite size scaling was used to determine the value of the critical exponents. The critical exponent values were found to be $\nu= 1.000 \pm 0.0002,\tilde\gamma=1.93 \pm 0.066, \gamma = 2.23\pm 0.164 $, $\beta=0$, and the critical disorder value is 0.490. The discontinuity in the staggered magnetization around the critical region is consistent with the value of $\beta$. The order of phase transition from the charge ordered phase to disordered phase is not clear.

</details>

## Condensed matter

### [Electric-field control of the Dirac spin liquid in spin-orbit-coupled triangular magnets](https://arxiv.org/abs/2612.12314)
*Yasir Iqbal* · `cond-mat.str-el` · arXiv:2612.12314v1 · relevance 0.18

- **In one sentence**: The paper argues that an electric field can couple linearly to the leading uniform instability of a proposed Dirac spin liquid on triangular Yb magnets, gapping the spinons and ordering the spins into a 120-degree state whose handedness follows the field, with dielectric, microwave and pyroelectric signals proposed for KYbSe2 and NaYbSe2.
- **In plain words**: The paper looks at a proposed quantum magnetic state, a "Dirac spin liquid," in certain layered materials made of ytterbium. In this state the magnetic moments stay disordered while their collective behavior mimics particles with no mass. The authors argue that strong spin-orbit coupling (a link between a particle's spin and its motion) lets an electric field act on the magnetic pattern, which would switch the material into an ordered magnetic state. They also propose experiments on two specific compounds that could test this.
- **Why it matters**: Being able to switch a quantum spin liquid with an electric field, and to read out the coupling electrically, would give a new handle on these exotic states and on how to measure them. The text itself is a theory proposal with predicted signals, so whether the effect appears in real samples is not yet shown.
- **Background needed**: - Spin: a tiny quantum magnetic moment carried by electrons or other particles.
- Spin liquid: a magnetic state where spins stay disordered even at very low temperature, rather than freezing into a pattern.
- Triangular lattice: a grid of magnetic sites arranged in triangles, which frustrates spins and can prevent simple ordering.
- Dirac spin liquid: a spin liquid whose low-energy excitations (spinons) behave like massless relativistic particles.
- Spin chirality: the sense of rotation of three neighboring spins around a triangle.
- Spin-orbit coupling: an interaction tying a particle's spin to its motion, which here makes the chirality respond to an electric field.
- 120-degree state: an ordered pattern where three spins on a triangle point 120 degrees apart.
- Scaling dimension: a number describing how fast correlations of an instability decay at a critical point.
- Dielectric, pyroelectric and microwave measurements: electrical and electromagnetic probes of how a material responds to fields, heat changes, or high-frequency waves. · level: research-level

<details><summary>Original abstract</summary>

The Dirac spin liquid proposed for triangular Yb magnets is a critical state with universal exponents, which its reported signatures do not fix. We show that its leading uniform instability transforms as the vector spin chirality, which strong spin-orbit coupling makes an electric dipole, so an electric field couples to it linearly. The field gaps the spinons and orders the spins in a $120^\circ$ state whose handedness follows the field. For KYbSe$_2$ and NaYbSe$_2$ we predict dielectric, microwave and pyroelectric signals that calibrate the coupling and measure the scaling dimension of this instability.

</details>

### [Quantum anomalous Hall and fractional quantum anomalous Hall effects in rhombohedral graphene](https://arxiv.org/abs/2612.12302)
*Sankar Das Sarma, Jacob R. Taylor* · `cond-mat.mes-hall` · arXiv:2612.12302v1 · relevance 0.17

- **In one sentence**: Calculates the moiré potential imposed by hBN on rhombohedral graphene for both hBN orientations and compares the resulting Chern and fractional Chern insulator phases using Hartree-Fock, time-dependent Hartree-Fock, and exact diagonalization.
- **In plain words**: Certain layered carbon materials, when placed on a sheet of boron nitride, can carry electric current along their edges with no resistance even without a magnetic field. This paper examines how the boron nitride's alignment with the graphene changes the effect, by computing the electric landscape it creates for both possible alignments. The authors find that the two alignments produce the same overall strength but different shapes, which leads to a fractional version of the effect for one alignment and a charge-density wave (an ordered, repeating pattern of electron density) for the other, while an ordinary insulator appears at unit filling.
- **Why it matters**: It tests whether a proposed mechanism for these zero-field topological states works for both possible hBN orientations, not just the one it was originally shown for. The text notes that experiments see integer and fractional states for both orientations, so the calculated difference between them is an open point that the mismatch raises; the paper does not say how this resolves it.
- **Background needed**: - Quantum anomalous Hall effect: electrons flow along edges without resistance and without an external magnetic field.
- Chern insulator: an insulator in the bulk whose edge states are protected by a topological number; the fractional version involves electrons forming collective states with fractional charge.
- Rhombohedral graphene: a stacking of graphene layers in a specific three-layer arrangement.
- hBN (hexagonal boron nitride): an insulating layered material often used as a substrate; its alignment angle with graphene creates a moiré (long-period interference) pattern.
- Moiré potential: a periodic electric landscape that modulates the electrons' energies.
- Hartree-Fock and exact diagonalization: approximate and numerical many-body methods for interacting electrons.
- Filling: the number of electrons per moiré unit cell, relative to the number needed to fill the lowest band. · level: research-level

<details><summary>Original abstract</summary>

Rhombohedral graphene aligned with hexagonal boron nitride (hBN) exhibits the quantum anomalous Hall effect and the fractional quantum anomalous Hall effect at zero magnetic field. Systems exhibiting these effects are also called Chern insulators and fractional Chern insulators. A recent theory attributes these effects to a moire potential that the filled valence bands imprint on the conduction electrons and demonstrates this mechanism for one of the two possible orientations of the hBN. We calculate this potential for both orientations and solve the resulting model in Hartree-Fock theory, in time-dependent Hartree-Fock theory, and by exact diagonalization. With the rigid-lattice graphene-hBN coupling used in that theory, the potentials for the two orientations have the same amplitude but different shapes. For the orientation treated there we find both the integer and the fractional Chern insulators. For the other orientation we find a topologically trivial insulator at unit filling and a charge-density wave at two-thirds filling. Experimentally, the integer and fractional Chern insulators are observed for both orientations.

</details>

## Particle physics

### [Neutral fermion dark matter in the extension of LRSM with three fermion triplets](https://arxiv.org/abs/2612.12540)
*Wen Lu, Wen-Hui Zhang, Ao Sun et al.* · `hep-ph` · arXiv:2612.12540v1 · relevance 0.21

- **In one sentence**: A proposed extension of the left-right symmetric model with three SU(2)_R triplet Weyl fermions, in which the lightest neutral mass eigenstate serves as a cold dark matter candidate that is claimed to satisfy relic abundance and direct detection bounds while also accommodating a 125 GeV Higgs and a possible 95 GeV scalar.
- **In plain words**: Physicists are looking for what dark matter, the invisible material that makes up most of the matter in the universe, could be made of. This paper extends an existing theory of particles with a new set of heavy, electrically neutral particles that could be that dark matter. The abstract reports that some parameter settings make the candidate consistent with how much dark matter exists and with detection experiments, and that the same model can also fit the known Higgs boson and a possible additional particle near 95 GeV.
- **Why it matters**: It proposes one model that tries to explain dark matter and a hinted-at extra particle near 95 GeV in the same framework, which is a notable combination to test. The abstract gives only the high-level claims, so how strong the fit is cannot be judged from this text alone.
- **Background needed**: - Dark matter: unseen matter whose gravity holds galaxies together; its identity is unknown.
- Relic abundance: the amount of dark matter left over from the early universe, which a candidate must match.
- Direct detection: experiments that look for dark matter particles hitting detectors on Earth.
- Standard Model: the current accepted theory of known particles and forces.
- Left-right symmetric model (LRSM): an extension of the Standard Model in which left- and right-handed particles are treated symmetrically, adding a second weak-force sector (SU(2)_R).
- Weyl fermion: a type of particle with a definite handedness; here they form triplets under SU(2)_R.
- Mass eigenstate: a particle with a definite mass, formed as a mix of the original fields.
- Higgs boson: the particle found in 2012, with mass about 125 GeV; GeV (giga-electronvolt) is a unit of mass/energy in particle physics.
- Diphoton excess: an unexpected surplus of events producing two photons, reported at around 95 GeV by CMS and ATLAS; LEP is an earlier collider whose data showed a related excess in Z-boson-plus-bottom-quark events. · level: research-level

<details><summary>Original abstract</summary>

To identify a viable dark matter candidate, we study an extension of the left-right symmetric model (LRSM) with three $SU(2)_R$ triplet Weyl fermions. In this model, the lightest neutral mass eigenstate formed from these fermions can serve as a cold dark matter candidate. For this dark matter candidate, the relic abundance and direct detection constraints can both be satisfied in some viable parameter spaces. At the same time, the model can accommodate not only the observed Higgs boson near $125$ GeV but also an additional scalar state near $95$ GeV that can account for the diphoton excesses reported by CMS and ATLAS, together with the LEP excess in the $Zb\bar b$ channel at a similar mass.

</details>

### [Exotic charged multiplets and millicharged dark matter](https://arxiv.org/abs/2612.11978)
*E. Castillo-Ruiz, G. Gambini, V. Pleitez et al.* · `hep-ph` · arXiv:2612.11978v1 · relevance 0.17

- **In one sentence**: A study of a scalar electroweak triplet whose electric charges come from a generalized Gell-Mann–Nishijima charge embedding rather than dark-photon kinetic mixing, with its lightest neutral-ish component proposed as a millicharged thermal dark-matter candidate for small κ.
- **In plain words**: The paper looks at a hypothetical new particle family, a set of three related scalar particles that feel the weak force, whose electric charges are assigned in a different way than usual. The authors take the lightest member, which carries a tiny fraction of an electric charge when a small parameter κ is near zero, as a possible form of dark matter. They then calculate how many of these particles would have been left over after the early universe cooled, including extra reaction channels, and report that this can match the observed dark-matter abundance.
- **Why it matters**: Dark matter is known to exist from its gravitational effects but its particle nature is unknown, so candidates that differ in charge and production history are worth checking. The text only shows that a relic-density calculation can be matched in this model; it does not say how the model would be tested, so its connection to experiments is not established from the text alone.
- **Background needed**: - Electric charge and how particle charges are assigned in a model (the Gell-Mann–Nishijima relation links charge to other quantum numbers).
- Electroweak triplet: a set of three particles that transform together under the weak force, here as scalars (spin-0).
- Millicharged particle: a particle with a charge much smaller than the electron's charge.
- Dark photon and kinetic mixing: a hypothetical hidden force carrier that can give particles a small charge through mixing with ordinary photons; this paper contrasts its approach with that.
- Thermal freeze-out: dark-matter particles are produced and destroyed in the hot early universe until expansion stops the reactions, leaving a fixed relic abundance.
- Annihilation and co-annihilation: reactions where dark-matter particles (or nearly degenerate partners) destroy each other, which set the leftover amount.
- Relic density: the present-day amount of dark matter per unit volume. · level: research-level

<details><summary>Original abstract</summary>

We study a scalar electroweak triplet whose charges follow from a generalized Gell-Mann--Nishijima construction rather than from dark-photon kinetic mixing. Familiar left-right, 3-3-1, and left-right 3-3-1 models illustrate other embeddings of the electric-charge operator. For the Standard Model embedding, the triplet has charges $(1+\kappa,2+\kappa,\kappa)$, and its lightest component serves as a millicharged dark-matter candidate for $|\kappa|\ll1$. Including annihilation and co-annihilation in the thermal freeze-out calculation, we show that this candidate can explain the observed dark matter relic density of the Universe.

</details>

## Nuclear physics

### [Microscopic model for the global spin polarization of $\Lambda$ hyperons in low-energy heavy-ion collisions](https://arxiv.org/abs/2612.12741)
*Yi-Liang Yin, Wen-Bo Dong, Dirk H. Rischke et al.* · `nucl-th` · arXiv:2612.12741v1 · relevance 0.14

- **In one sentence**: A microscopic calculation, using nonlocal nucleon-nucleon collisions near the Λ production threshold and chiral perturbation theory, derives an analytical spin-dependent cross section and compares the resulting Λ global spin polarization with STAR (Au+Au, 3 GeV) and HADES (Ag+Ag, 2.55 GeV) data.
- **In plain words**: When heavy nuclei such as gold smash into each other at low energies, the strange particles they create (Λ hyperons) can end up with their internal spins lined up with each other. This paper builds a theoretical model of the tiny collisions between individual protons and neutrons that produce these particles, and derives a formula for how much alignment results. The authors report that their numbers match measured data from two experiments, which they take as support for their picture.
- **Why it matters**: Measured spin alignment of hyperons in low-energy collisions has been hard to explain, so a microscopic model that matches two experiments is of interest to people studying how matter behaves under extreme conditions. The text does not show how sensitive the agreement is to the approximations used, so the strength of the evidence should be judged after checking the full paper.
- **Background needed**: - Heavy-ion collisions: nuclei like gold smashed together at high speed to briefly create hot, dense matter.
- Λ hyperon: a short-lived particle containing a strange quark; its spin direction can be measured from how its decay products are emitted.
- Global spin polarization: an average alignment of spins across all particles produced in one collision, tied to the collision's angular momentum.
- Threshold energy: the minimum collision energy needed to create a Λ particle at all; the paper studies collisions just above this.
- Nonlocal collisions: the model treats the colliding nucleons as spread-out wave packets rather than point particles.
- Chiral perturbation theory: an effective theory of strong interactions used to describe pions and kaons at low energies.
- STAR and HADES: particle detector collaborations at the RHIC and GSI facilities, respectively. · level: research-level

<details><summary>Original abstract</summary>

The global spin polarization of $\Lambda$ hyperons in low-energy Au+Au collisions is calculated in the framework of nonlocal $NN\rightarrow N\Lambda K$ collisions and chiral perturbation theory, where $N$ denotes the nucleon and $K$ the Kaon. At the threshold energy for $\Lambda$ production in $NN$ collisions, by employing the narrow wave-packet and near-threshold approximations, an analytical formula can be derived for the spin-dependent cross section at a specific impact parameter and therefore for the global spin polarization of the $\Lambda$ hyperon. The calculation is extended to $NN$ collisions at 3 GeV, a little above the threshold for $\Lambda$ production, without using the near-threshold approximation. The numerical results agree with the experimental data for Au+Au collisions at 3 GeV by the STAR collaboration and Ag+Ag collisions at 2.55 GeV by the HADES collaboration, which provides strong evidence for nonlocal $NN$ collisions near (or slightly above) the threshold of $\Lambda$ production as a possible explanation for the measured global spin polarization of hyperons in low-energy heavy-ion collisions.

</details>

### [Production Rate for Polarised Dileptons from Quark-Gluon Plasma](https://arxiv.org/abs/2612.12842)
*Moulindu Kundu, Aritra Bandyopadhyay, Victor E. Ambrus* · `hep-ph` · arXiv:2612.12842v1 · relevance 0.12

- **In one sentence**: The paper derives a dilepton production rate from quark-gluon plasma that is resolved by the spin vectors of the lepton and antilepton, and reports that opposite-spin pairs are favoured, with the effect growing with lepton mass.
- **In plain words**: Heavy particles called quarks and gluons briefly form a very hot, dense soup, the quark-gluon plasma, in collisions at particle accelerators. This paper asks how often that soup produces pairs of a lepton and its antiparticle (such as an electron and a positron), and it tracks the spin of each member of the pair, a kind of built-in orientation. The authors report that pairs with opposite spin orientations come out more often than pairs with aligned spins, and that this difference becomes larger for heavier leptons.
- **Why it matters**: Dileptons are used by researchers as a probe of the plasma's conditions, because they escape the hot medium largely unchanged. Showing that spin orientation changes the rate adds a new detail that measurements could in principle check, though the text alone does not establish how large the effect would be in experiments.
- **Background needed**: - Quark-gluon plasma (QGP): a state of matter with free quarks and gluons, thought to exist at extreme temperatures such as those in heavy-ion collisions.
- Dilepton: a lepton (e.g. electron or muon) paired with its antiparticle, produced in the plasma and measured in detectors.
- Production rate: how many such pairs are created per unit time and volume at a given temperature.
- Photon self-energy and current-current correlator: standard theoretical quantities from which the rate is usually computed.
- Tensors (photonic and leptonic): mathematical objects whose contraction gives the rate; here the leptonic tensor is written using spin vectors.
- Spin vector and rest frame: a direction describing a particle's spin, defined in the frame moving with the particle.
- Massless limit: the case where the lepton mass goes to zero; the authors state the rate has a smooth limit there. · level: research-level

<details><summary>Original abstract</summary>

Dileptons (lepton-antilepton pairs) are considered to be an important observable, in the context of studying the characteristics of quark gluon plasma (QGP). Historically the Dilepton Production Rate (DPR) is expressed in terms of the thermal expectation value of the current-current correlator or the imaginary part of the photon self-energy. Evaluation of DPR involves contraction of two rank-2 tensors: the Photonic Tensor and the Leptonic Tensor. To account explicitly for individual polarisation states, we express the rate as a function of the local rest frame lepton and antilepton spin vector. We find that lepton-antilepton pairs with opposite spin orientations are produced more abundantly than pairs with aligned spins. This asymmetry in the production rates becomes increasingly pronounced with increasing lepton mass. Even though our formalism defines the spin vector only for massive particles, we show that the massless limit for the rate can be taken smoothly.

</details>

## Quantum information and computing

### [Design and Analysis of Quantum Key Distribution Protocols](https://arxiv.org/abs/2612.12728)
*Rashi Jain* · `quant-ph` · arXiv:2612.12728v1 · relevance 0.13

- **In one sentence**: A thesis that studies extensions and modifications of existing quantum key distribution protocols and analyzes their performance under different eavesdropping conditions.
- **In plain words**: This thesis is about quantum key distribution, a way for two parties to agree on a secret key using quantum physics so that an eavesdropper can be detected. The author modifies and extends some existing versions of these protocols and checks how well they hold up under different kinds of spying. The provided text is only the introduction, so it does not show the specific results.
- **Why it matters**: Secure key exchange matters as online transactions grow and as quantum computers threaten today's public-key methods. The text does not give specific findings, so its contribution beyond the general topic cannot be judged from this excerpt.
- **Background needed**: - Cryptography: methods for keeping messages secret, usually relying on a shared secret key.
- Key distribution: the hard step of getting both parties the same secret key over a channel others can observe.
- Quantum key distribution (QKD): uses properties of quantum particles, such as the fact that measuring them can disturb them, so tampering is noticeable.
- Eavesdropping: an attacker trying to intercept or copy the key; protocols are analyzed by how much they reveal under various attack models. · level: research-level

<details><summary>Original abstract</summary>

Over the last decade, there has been a significant rise in online transactions, e-commerce activities and digital communication. Along with these, cyber-attacks have also observed a rapid increase. This has questioned the security of sensitive information such as PINs, credit card numbers, etc. being exchanged over the public channel using the methods of classical cryptography, ensuring the security of the key responsible for secure communications. But with the recent development of quantum computers, the classical community has had a shakedown, emphasizing on the urgent need of new cryptographic methods that stand strong against both classical and quantum attackers. The distribution of the secret key which is used for secure communication over a classical channel is the one of the most challenging tasks. The most developed field of quantum information theory today is quantum cryptography, in particular, quantum key distribution (QKD). \\ In this thesis, we investigate a few extensions and modifications of existing QKD protocols and analyze their performance under different eavesdropping conditions.

</details>

### [Belief Propagation for Tensor Networks: A Free Energy Perspective](https://arxiv.org/abs/2612.13693)
*Joseph Tindall, Johnnie Gray, Siddhant Midha et al.* · `quant-ph` · arXiv:2612.13693v1 · relevance 0.12

- **In one sentence**: A perspective framing tensor network belief propagation and its extensions as region-based approximations of the free energy of a tensor network, covering stationary Bethe-type fixed points, generalized message passing (e.g., CTMRG), and loop/cluster corrections.
- **In plain words**: Tensor networks are a way of writing down and calculating with the huge sums that describe quantum many-body systems. This perspective paper explains several methods for approximately evaluating them, such as belief propagation, all as different ways of approximating one quantity called the free energy. It also surveys where these methods have been applied, including quantum dynamics and equilibrium physics of hard quantum models.
- **Why it matters**: Belief propagation and related message-passing methods are a practical route to simulating quantum systems, so a single unifying view of them may help researchers choose and improve algorithms. The text is a survey and does not report a new single result, and it lists open problems rather than settled answers, so its practical impact remains to be seen.
- **Background needed**: - Tensor network: a grid or graph of multi-dimensional arrays used to represent or contract large quantum states or partition sums compactly.
- Free energy (F = -log Z): a quantity from statistical physics, where Z is a partition function summing over all configurations; approximating F approximates the total weight of the system.
- Belief propagation (BP): an iterative message-passing rule, originally from statistical inference and error-correcting codes, that passes local information between neighbouring nodes.
- Bethe approximation: the simplest BP-based free energy estimate, built from pairwise local pieces.
- Region-based approximation: improving the estimate by using larger overlapping clusters of nodes.
- CTMRG (corner transfer matrix renormalization group): a standard tensor network contraction algorithm that the paper says can be cast within generalized message passing.
- Loop/cluster corrections: adjustments to the BP estimate that account for short cycles in the network. · level: research-level

<details><summary>Original abstract</summary>

Belief propagation (BP), long a workhorse of statistical inference and error correction, has emerged as a powerful tool for contracting and optimizing tensor networks. In this Perspective we present tensor network BP and its extensions from a single viewpoint: the region-based approximation of the free energy $F = -\log Z$ associated with a tensor network. BP makes the simplest such approximation, the Bethe free energy, stationary. Its stationary point then provides the environments, gauges and gate updates at the heart of many practical tensor network algorithms used for quantum simulation. Building the free energy from larger regions opens up two routes beyond the Bethe approximation. One makes the corresponding enlarged free energy stationary, giving generalized message passing procedures within which algorithms such as CTMRG can be formulated. The other route evaluates the larger-region free energy at the BP messages, giving loop and cluster corrections whose convergence can, under suitable conditions, be rigorously established. We survey applications to quantum dynamics and to the equilibrium physics of challenging quantum models, and close with our outlook on the open problems and opportunities in the fields of many-body physics, quantum computation, error correction and statistical physics.

</details>

## Optics and atomic physics

### [Restoration of Exceptional-Point Response in Dissipatively Coupled Nonlinear Cavities](https://arxiv.org/abs/2612.12342)
*Takahiro Uemura, Kota Yagi, Kenta Takata et al.* · `physics.optics` · arXiv:2612.12342v1 · relevance 0.09

- **In one sentence**: Shows that gain-saturation nonlinearity can restore exceptional-point-like steady-state responses in dissipatively coupled cavities with broken anti-PT symmetry, without restoring an exact linear degeneracy, and extends the effect to multicavity systems.
- **In plain words**: Exceptional points are special tipping spots in systems that gain and lose energy, where responses can become unusually sensitive, but small imperfections usually destroy them. This paper studies pairs (and larger groups) of coupled optical cavities, which are tiny resonators that trap light, and reports that when the amplifying gain saturates, the system still shows exceptional-point-like behavior even though the exact special condition is not met. The text describes this as an asymptotic approach as gain increases, and separately compares it with exact formation at finite gain under self-consistent gain adjustment.</plain>
<parameter name="why">It offers a way to keep the strong, sensitive responses associated with exceptional points when perfect symmetry cannot be maintained, which could matter for sensing or laser design. The text is theoretical and gives no experimental validation or application results, so its practical impact is uncertain.</why>
<parameter name="background">- Non-Hermitian systems: physical systems with net gain and loss, not conserving energy in the usual closed way.
- Exceptional point (EP): a special condition where two modes merge into one and the system's response becomes highly sensitive.
- Anti-PT symmetry: a combined parity and time-reversal-type symmetry with gain and loss; breaking it removes the exact degeneracy.
- Gain saturation: an amplifier's gain drops as the light intensity grows, which introduces nonlinearity.
- Frequency synchronization and phase locking: coupled oscillators settling to a common frequency and a fixed relative phase (here near pi/2).
- Eigenvector nonorthogonality: the system's natural modes stop being perpendicular, a signature linked to sensitivity.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Exceptional points (EPs) in non-Hermitian optics promise singular responses, but EP-enhanced functionalities are readily degraded when symmetry-breaking perturbations lift the underlying degeneracy. We show that gain-saturation nonlinearity enables the recovery of EP responses in dissipatively coupled cavities with broken anti-PT symmetry. For equal gain-saturation coefficients, increasing the gain produces nonlinear bifurcations accompanied by frequency synchronization, phase locking near $\pi/2$, and strongly enhanced eigenvector nonorthogonality, while the state-dependent Hamiltonian approaches an EP asymptotically. We also distinguish this asymptotic mechanism from exact EP formation at finite gain through self-consistent gain compensation. The same nonlinear framework extends to multicavity systems, where bifurcation-assisted synchronization and enhanced nonorthogonality also arise. Our results establish gain saturation as a route to recovering EP-like steady-state signatures without restoring an exact linear degeneracy.

</details>

### [Identification of the thorium defect sites in 229Th:CaF2 nuclear clocks](https://arxiv.org/abs/2612.12630)
*Han Wang, Rundong Zhao* · `physics.atom-ph` · arXiv:2612.12630v1 · relevance 0.09

- **In one sentence**: A theoretical study that uses all-electron four-component relativistic calculations to assign the four measured thorium environments in laser-excited 229Th:CaF2 nuclear clock crystals to specific defect structures (a single Th-Ca substitution with charge-compensating fluoride interstitials, which hops among cages, and three symmetric dimers).
- **In plain words**: Researchers are trying to build a very precise clock based on a tiny change in the nucleus of a thorium atom, embedded in a calcium fluoride crystal. The crystal shows four distinct signals, but nobody knew which atomic arrangement in the crystal produces each one, and earlier calculations disagreed. This paper uses detailed quantum calculations to match each signal to a proposed arrangement of thorium atoms and nearby fluoride ions, and describes how these arrangements form as the crystal cools.
- **Why it matters**: The clock's performance depends on which thorium site is the one that is actually driven by the laser, so identifying the sites is a necessary step toward using these crystals as nuclear clocks. The text does not report measured clock performance, so its direct practical impact is not yet shown.
- **Background needed**: - Nuclear clock: a clock that counts oscillations of a transition inside an atomic nucleus rather than in the outer electrons, potentially very stable.
- Thorium-229 isomer: an unusually low-energy excited state of the thorium nucleus that can be reached with laser light.
- CaF2 crystal: calcium fluoride host lattice in which thorium atoms sit in place of calcium.
- Defect site: a location in a crystal where an impurity or missing/extra atom changes the local structure.
- Interstitial fluoride (Fi): an extra fluoride ion squeezed into a gap between lattice sites, used to balance charge.
- Electric field gradient and Mössbauer lineshape: measured quantities that reveal how symmetric the electric environment around a nucleus is.
- Monomer and dimer: a single defect versus a pair of defects; the notation [211] and [110] describes their relative positions.
- Relativistic treatment: calculations that include effects from electrons moving near the speed of light, important for heavy atoms like thorium. · level: research-level

<details><summary>Original abstract</summary>

Laser excitation of the nuclear isomer in 229Th-doped CaF2 (229Th:CaF2) promises solid-state nuclear clocks of exceptional stability and fundamental-physics sensitivity. Precision spectroscopy resolves four reproducible thorium environments, yet their underlying atomic structures remain unknown. Theoretical studies disagree, predicting even opposite electric-field-gradient signs for the simplest fluoride-compensated monomer, due to symmetry-trapped relaxations and incomplete relativistic treatments. Here we resolve these discrepancies and assign all four spectroscopic sites using an all-electron four-component relativistic framework uniting monopole shifts, electric-field-gradient tensors, M\"ossbauer lineshape bounds, and cage kinetics. We show that all four sites emerge sequentially from a single ThCa + 2Fi building block: isolated monomers break symmetry and hop rapidly among eight equivalent cages at room temperature, averaging their field gradient to zero to yield cubic Site 1 and its megahertz linewidth. Exothermic pairing during cool-down populates three symmetric dimers matching the quadrupole-split lines: a long-range [211] pair forms primary clock Site 2 without magnetic dipolar broadening, a [200] pair forms Site 4, and a [110] pair forms Site 3 while revealing near-complete cancellation between opposing Dirac spinor densities inside the 229Th nucleus.

</details>

## Fluids and plasma

### [Variational Quantum Algorithms for Fluid Dynamic Problems with Unstructured Dense Operators and Efficient Upwind Schemes](https://arxiv.org/abs/2612.13489)
*Sergio Bengoechea, Paul Over, Alexios A. Michailidis et al.* · `quant-ph` · arXiv:2612.13489v1 · relevance 0.13

- **In one sentence**: Variational quantum algorithms are applied to a linear panel-method airfoil flow and a nonlinear Burgers' equation, using upwind-biased convection schemes, operator-learned shallow circuits for dense non-unitary matrices, and a single-ancilla block encoding in a Hadamard test.
- **In plain words**: This paper asks whether quantum computers can help simulate how fluids move, using two test problems: smooth airflow around an airfoil and the Burgers' equation, a simplified model of fluid motion with shocks. The authors run noise-free computer simulations of their quantum method and report that its answers match classical reference solutions to a relative error of about 10^-4 percent. The simulations are idealized, so they do not show how the method would behave on real quantum hardware.
- **Why it matters**: Fluid simulation is a costly, widely used task, so methods that could make it cheaper are of interest. The reported agreement is for ideal, noise-free simulations only, and the text does not establish a speed advantage over classical solvers, so its practical significance is uncertain.
- **Background needed**: - Variational quantum algorithm: a hybrid method where a quantum circuit with adjustable parameters is tuned by a classical optimizer.
- Panel method: a classical technique for computing inviscid (no-friction) flow around a body such as an airfoil.
- Burgers' equation: a simplified nonlinear equation for fluid velocity, used as a testbed for fluid solvers.
- Peclet number: a ratio comparing how strongly a flow carries material along versus how much it spreads by diffusion; high values make numerical solutions prone to spurious wiggles.
- Upwind scheme: a numerical method that takes derivatives from the direction the flow comes from, which damps those wiggles.
- Hadamard test: a quantum circuit that estimates a quantity linked to a matrix or operator using one extra helper qubit.
- Block encoding: embedding a non-unitary (not norm-preserving) matrix inside a larger unitary quantum operation.
- State tomography: fully reconstructing a quantum state through many measurements, which the method avoids. · level: research-level

<details><summary>Original abstract</summary>

This article presents variational quantum algorithms for prototypical linear and nonlinear problems of computational fluid dynamics. For the linear case, a Hadamard-test-based protocol is applied to analyze the inviscid flow around an airfoil, modeled by the classical panel method. The framework is further extended to solve the nonlinear Burgers' equation using semi-implicit time integration. Spurious oscillations at high P\'eclet numbers are suppressed by efficiently incorporating upwind-biased discretization schemes for the convective term into the variational framework. The local flow direction required by these schemes is obtained by combining front-tracking with a measurement strategy that enables selective readouts at specific locations of the quantum register. As a result, neither full state tomography nor classical min/max operations are needed. In the presented methodology, operator learning techniques are used to obtain a shallow gate sequence that represents the resulting dense, non-unitary matrix. Additionally, the block encoding of non-unitary operators employs a single ancilla qubit that avoids post-selection and mid-circuit measurements within the Hadamard test. In both applications, noise-free state-vector simulations agree with the classical reference solutions to relative errors of about $10^{-4}\,\%$.

</details>

### [Full-wave theory of Langmuir wave kinematics and spectral evolution in triangular plasma density cavities](https://arxiv.org/abs/2612.13070)
*D. Tsiklauri* · `astro-ph.SR` · arXiv:2612.13070v1 · relevance 0.12

- **In one sentence**: A full-wave analytical treatment of how Langmuir waves refract inside a shallow triangular plasma density cavity with a linear overdense shoulder, examining backward-wave generation with frozen ions and multi-bounce spectral evolution.
- **In plain words**: This paper is about electrostatic waves in a plasma, the ionized gas found in space, that can bounce around inside a dip in density. The authors use a mathematical model of such a dip to argue that the bending of these waves inside the dip alone can send some of them back the way they came, without needing moving ions. They also describe how the balance between forward- and backward-moving wave peaks changes over repeated bounces.
- **Why it matters**: Backward-travelling plasma waves appear in space plasmas such as solar-wind and planetary environments, so a simple deterministic mechanism for them could matter for interpreting those observations. The text does not show how well the model matches real observations, so its relevance to space data is not established here.
- **Background needed**: - Plasma: a gas of charged particles (electrons and ions) that responds collectively to electric fields.
- Langmuir wave: a fast electrostatic oscillation of the electrons in a plasma.
- Wavenumber: a measure of how short a wave's wavelength is; a negative value means the wave travels in the opposite direction.
- Density cavity: a local dip in plasma density; the triangular shape is an idealized model.
- Frozen-ion approximation: treating the heavy ions as stationary, so only electron motion matters.
- Particle-in-Cell (PIC) simulation: a computer method that tracks many individual particles to model plasma.
- Zakharov equations: a standard set of equations describing Langmuir waves coupled to ion density fluctuations.
- Full-wave theory: solving the wave equation exactly, rather than approximating the wave as a ray (ray tracing).
- Quasi-linear relaxation: a slow process in which a wave field gradually changes the particle distribution it interacts with. · level: research-level

<details><summary>Original abstract</summary>

We present a rigorous full-wave analytical theory establishing that linear wave refraction within a shallow, perfectly symmetric triangular plasma density cavity adjoined on the right by a linear overdense shoulder acts as a highly efficient, deterministic source for backward-propagating Langmuir waves. For decades, negative-wavenumber Langmuir generation has been attributed either to stochastic wavenumber diffusion or to non-linear three-wave decay instabilities requiring mobile ions. However, first-principles Particle-in-Cell simulations by Thurgood and Tsiklauri (2016) demonstrate that backward waves emerge robustly inside localized plasma structures even when ion dynamics are completely frozen, indicating a purely linear wave refraction mechanism. By solving the frozen-ion Zakharov equations exactly across a triangular cavity, we transcend the limitations of classical ray tracing, which breaks down near the zero-wavenumber turning layer. The long-term multi-bounce evolution of bounded wave packets is investigated across the characteristic quasi-linear relaxation timescale established for uniform electron beam configurations in space plasmas. Tracking these repeated transits across the linear density walls reveals a systematic downward compression of the resonant boundary wavenumbers and an inward contraction of the classical turning point coordinates via cumulative non-adiabatic boundary phase-slippage. Crucially, the ratio of the maximum forward-to-backward spectral peak heights evolves from a highly directional, asymmetric unidirectional launch state at the initial bounce toward a quasi-symmetric spectral balance at the final bounce limit via cumulative non-adiabatic boundary phase-slippage and dispersive spectral redistribution. This provides a novel full-wave description of Langmuir wave transport and spectral evolution in inhomogeneous space plasmas.

</details>

## Biological physics

### [Elastocapillary Dynamics of Twistable Filaments in Multicomponent Fluids](https://arxiv.org/abs/2612.12752)
*Sihan Liu, Andrej Ko\v{s}mrlj, Hongbo Zhao* · `cond-mat.soft` · arXiv:2612.12752v1 · relevance 0.05

- **In one sentence**: A continuum model couples a twistable elastic rod (a stand-in for supercoiled DNA) to a multicomponent phase-field fluid, using a combined free energy of stretching, bending, twisting, Flory–Huggins mixing and interfacial gradient terms, and reports that torsional stress promotes filament compaction.
- **In plain words**: The paper studies how a flexible, twisted thread, such as a strand of DNA, behaves when it sits in a liquid made of several mixing components, like droplets forming in a cell's nucleus. The authors built a computer model that tracks both the thread's stretching, bending and twisting and how the surrounding fluid separates into phases. Based on the text, their main reported finding is that twisting stress in the filament pulls it into a more compact shape through its interaction with the fluid.
- **Why it matters**: Genome folding and the formation of protein condensates in cells are active research topics, and this work suggests that twist in DNA could influence them through fluid coupling. The text does not give quantitative results or experimental tests, so the biological significance remains a hypothesis to be checked.
- **Background needed**: - Elastocapillary: elastic objects (like a thin rod) interacting with liquid surfaces and interfaces, where surface tension and elasticity both matter.
- Supercoiling: when DNA is twisted beyond its relaxed state, like an overwound rubber band, during transcription and replication.
- Multicomponent fluid / phase field: a liquid mixture of several substances that can separate into regions; a phase-field model describes these regions with a smooth variable (volume fraction) rather than sharp boundaries.
- Flory–Huggins theory: a standard mathematical description of how polymers and solvents mix or separate.
- Free energy functional: a single expression whose minimization or evolution describes how the system settles over time.
- Biomolecular condensates: droplet-like assemblies of proteins and nucleic acids inside cells. · level: research-level

<details><summary>Original abstract</summary>

The elastocapillary interaction between a flexible filament and a surrounding multicomponent liquid is a fundamental problem in soft matter mechanics. A typical biological realization is DNA, whose semi-flexible structure interacts intimately with complex protein environments during genome organization. Unlike conventional polymer models that neglect torsional elasticity, DNA can store torsional stress due to its double-helical structure. Such stress can be generated during transcription and replication, leading to supercoiling. However, the thermodynamic coupling between supercoiling and the surrounding complex fluid, relevant to processes such as the formation of transcriptional condensates and chromosome segregation, remains largely unexplored. Here, we develop a theoretical continuum framework to simulate the elastocapillary dynamics of a twistable elastic rod coupled to a multicomponent phase field. By constructing a unified free energy functional that integrates the stretching, bending, and twisting elasticity of the filament with Flory--Huggins mixing thermodynamics and interfacial gradient energies, we capture the intricate feedback between mechanical stress and local component volume fractions. Using this model, we demonstrate that torsional stress promotes filament compaction through its coupling to the surrounding fluid. Beyond genome organization, this framework provides a general platform for investigating the interplay of filament elasticity and phase behavior in both microscopic and macroscopic elastocapillary systems.

</details>

### [Collective ordering regulates escape in confined active systems](https://arxiv.org/abs/2612.13672)
*Ludivine Sanchez Arias, Horacio Serna, Marco Polin et al.* · `cond-mat.soft` · arXiv:2612.13672v1 · relevance 0.05

- **In one sentence**: Study of how cell-cell interactions that form a dense condensed phase of microswimmers inside spherical, aperture-bounded domains set the kinetics of escape through a narrow opening, with the condensate acting as a slow source of fast escapers until it is depleted.
- **In plain words**: The paper asks how a crowd of tiny swimming cells gets out of a round container through a small hole. The authors find that the cells can bunch together into a dense cluster, and that this cluster slowly 'evaporates', feeding a steady stream of fast swimmers out of the opening. Once the cluster is used up, the escape settles into the simple, memoryless pattern expected when each cell leaves on its own.
- **Why it matters**: The work offers a physical model for how microbes such as zoospores might be released in a coordinated way from spherical sporangia through openings called opercula, though the text presents this as a framework rather than a tested explanation of that biology. It also adds to understanding of how collective order changes non-equilibrium transport in confined active matter.
- **Background needed**: - Microswimmers: self-propelled microscopic organisms or particles that swim on their own.
- MIPS (motility-induced phase separation): a process where fast-moving particles that interact crowd together and separate into dense and dilute regions, even without attraction between them.
- Condensate: here, the dense cluster of cells formed by that separation.
- Non-exponential vs exponential decay: exponential decay means the escape rate is constant over time, as for independent particles; non-exponential means the rate changes, here because the cluster supplies escapers over time.
- Aperture: the narrow opening in the container's wall.
- Sporangium and operculum: the spherical spore-producing sac of a parasite and its lid-like opening, used here as the example application. · level: research-level

<details><summary>Original abstract</summary>

How does collective organization control the escape of active particles from confinement? We investigate this question for microswimmers confined in spherical domains with a narrow aperture. Cell-cell interactions drive the population into a dense, MIPS-like condensed phase that fundamentally reshapes the escape dynamics. The condensate generates two dynamically coupled subpopulations: slowly swimming cells trapped in the condensed phase and fast, freely swimming cells that escape efficiently through the aperture. Continuous non-equilibrium evaporation of the condensate therefore acts as a source of escaping swimmers, producing non-exponential escape kinetics governed by the lifetime of the condensed phase. Once the condensate is depleted, the dynamics cross over to simple exponential decay, characteristic of independent escape. We show how this collective-to-independent transition depends on density, confinement geometry and cell-wall interactions. These results reveal condensate evaporation as a mechanism for regulating escape in confined active matter and provide a physical framework for the collective release of microbial parasites through opercula, where motile zoospores emerge from spherical sporangia.

</details>

## Climate, atmosphere and Earth

### [Atmospheric blocking steers atmospheric rivers poleward and fuels polar warm extremes](https://arxiv.org/abs/2612.13574)
*Yuan-Bing Zhao, Lei Wang, Michael Battalio* · `physics.ao-ph` · arXiv:2612.13574v1 · relevance 0.09

- **In one sentence**: Using ERA5 reanalysis and a global atmospheric river catalog for 1979–2019, this study examines how atmospheric blocking shifts atmospheric river occurrence poleward and links AR–blocking overlap to warm temperature extremes at high latitudes in both hemispheres.
- **In plain words**: This paper looks at how large, slow-moving high-pressure weather systems, called atmospheric blocks, change the paths of "atmospheric rivers," which are long bands of concentrated water vapor that carry moisture through the sky. The authors find that blocks push these moisture bands toward the poles and that when they overlap, the nearby polar regions tend to become unusually warm.
- **Why it matters**: Warm extremes in polar regions matter for ice melt and local impacts, and the text suggests blocking-related moisture transport may be one link in that chain. The reported correlations are across individual events and the text does not establish causation, so the strength of this mechanism remains to be tested by others.
- **Background needed**: - Atmospheric blocking: a persistent high-pressure system that stalls or diverts the usual westerly flow of weather in mid-latitudes.
- Atmospheric river: a narrow, elongated corridor of water vapor in the air that transports large amounts of moisture, often producing heavy rain or snow when it reaches land.
- ERA5: a widely used global weather dataset that reconstructs past atmospheric conditions from observations and a forecast model.
- Moist static energy transport: the movement of heat and moisture energy by air flow, measured in petawatts (PW, a unit of power; 1 PW = 10^15 watts).
- Climatology: the long-term average conditions used as a baseline for judging what counts as unusual.
- Percentile extreme: e.g., the 99th percentile is a temperature so high that it is exceeded only about 1% of the time under normal conditions.
- Correlation (r): a measure from -1 to 1 of how closely two quantities move together; it does not by itself prove one causes the other. · level: research-level

<details><summary>Original abstract</summary>

Atmospheric blocking reorganizes heat and moisture transport across the extratropics, yet how it redirects atmospheric rivers (ARs) and shapes high-latitude temperature extremes remains poorly understood. Using ERA5 and a global AR catalog for 1979-2019, we investigate blocking-related AR and temperature variability across both hemispheres and seasons. Blocking systematically shifts AR occurrence poleward, increasing its frequency by more than 50% poleward of major blocking regions while decreasing it by more than 50% equatorward. As blocks develop, zonally integrated poleward moist static energy transport strengthens, with winter increases exceeding 0.5 PW. AR occurrence peaks near blocking maturity on the poleward flank, while surface warming peaks later and persists into decay. In both hemispheres during winter, warming exceeds 4 K, and the 99th-percentile warm extremes occur more than four times as frequently as climatology. Across individual blocking events, accumulated AR-blocking overlap is consistently correlated with accumulated poleward-sector warming (r = 0.53-0.63). Events with greater AR overlap exhibit stronger and more persistent warming, with mean peak anomalies reaching approximately 6 K in both hemispheres. Our findings identify blocking-AR interactions as a key link between midlatitude circulation and polar warm extremes.

</details>

### [Strengthened Warm Conveyor Belts Amplify Upper-level Rossby Wave Extremes in a Warming Climate](https://arxiv.org/abs/2612.12563)
*Zhaoyu Liu, Lei Wang, Tiffany A. Shaw* · `physics.ao-ph` · arXiv:2612.12563v1 · relevance 0.08

- **In one sentence**: Using a global link between warm conveyor belts and upper-level Rossby wave events, this paper finds that these moist air streams disproportionately amplify the most extreme waves and may help explain the stronger extreme-wave response to warming in CMIP6 projections.
- **In plain words**: The paper looks at long, wavelike swings in the high-altitude winds that steer weather across the mid-latitudes. It focuses on warm, moist air streams that rise out of storms, and asks how much they shape those wind waves, especially the largest ones, and how this may change as the planet warms. The authors report that these air streams barely affect small or moderate waves but account for roughly 30% of the peak height of the most extreme ones on average.
- **Why it matters**: Extreme upper-level wave events are linked to heatwaves, cold snaps and flooding, so a mechanism that strengthens only the most extreme waves could matter for how such events change under warming. The text suggests this helps explain why climate models project a larger response for extreme waves than for average ones, but the abstract alone does not show how firm that link is.
- **Background needed**: - Rossby waves: large, slow meanders in the high-altitude jet stream that steer weather systems.
- Warm conveyor belt (WCB): a strip of warm, moist air that rises rapidly out of a storm system, releasing heat and rain as it climbs.
- Mid-latitudes: the zones between the tropics and the poles, where most of the world's weather systems travel.
- Percentile: a rank within a distribution; the 99th percentile means waves larger than 99% of all recorded waves.
- CMIP6: the sixth set of coupled climate model simulations used in international climate assessments.
- m/s/K: change in wave activity (metres per second) per degree of global warming (kelvin). · level: research-level

<details><summary>Original abstract</summary>

Warm Conveyor Belts (WCBs) are coherent warm and moist air streams embedded within traveling midlatitude storms. They transport large amounts of heat and moisture poleward and upward, producing clouds and heavy precipitation while modifying the upper-level atmospheric circulation. However, how WCBs shape Rossby waves and how their influence changes in a warming climate remain unclear. Here, by linking WCBs to upper-level Rossby wave events globally, we show that their influence is strongly nonlinear across the wave amplitude distribution. WCBs have little effect on weak-to-moderate waves but emerge as a key driver for the most extreme waves (e.g. >99th percentile), contributing approximately 30% of their peak amplitude on average. This preferential amplification helps explain the stronger response of extreme upper-level waves to global warming in CMIP6 model projections. In winter, 99th-percentile wave activity increases by up to 10 m/s/K, compared with up to 2 m/s/K for mean wave activity. Averaged across the extratropics, the extreme response exceeds four times the mean response.

</details>

## Cosmology

### [A model-independent likelihood for the DES 3x2pt analysis](https://arxiv.org/abs/2612.13654)
*Marco Raveri, Rojin Bayati, Giulia Campailla et al.* · `astro-ph.CO` · arXiv:2612.13654v1 · relevance 0.15

- **In one sentence**: The paper presents a model-independent likelihood for the DES Year 6 3x2pt analysis in Cobaya, which queries the theory code only for distances and the relevant fields (Weyl potential, density and velocity, Newtonian potential) and is applied to a dark energy fluid with clustering beyond LCDM.
- **In plain words**: Large sky surveys measure how galaxies are spread out and how their shapes are bent by gravity, and those measurements are turned into constraints on the contents of the universe. This paper rebuilds the statistical tool used for one such survey (the Dark Energy Survey) so that it makes fewer built-in assumptions about the underlying physics. The authors report that in the standard model the new version gives the same results and runs faster, while in a more general model it shows that the usual assumptions can noticeably bias the answers.
- **Why it matters**: Assumptions baked into analysis software can quietly shift cosmological conclusions, so a version that lets the theory be varied more freely is useful for testing alternatives to the standard model of cosmology. The text does not indicate wider implications beyond this analysis pipeline, and I cannot judge from the abstract alone how large the bias is in practice.
- **Background needed**: - Cosmology studies the large-scale structure and history of the universe.
- LCDM is the standard model of cosmology, with dark energy as a cosmological constant and cold dark matter.
- 3x2pt refers to combining three measurements: galaxy clustering and galaxy-galaxy lensing and cosmic shear (how distant galaxy shapes are distorted by foreground mass).
- A likelihood is the function that scores how well a model's predictions match the data; a posterior is the resulting range of parameter values consistent with the data.
- Weyl and Newtonian potentials describe how gravity bends light and pulls matter, respectively.
- Intrinsic alignments are galaxy shape correlations that are not caused by lensing and must be modeled out.
- Calibration priors are external constraints on survey systematics, such as redshift distributions and shear biases.
- Cobaya is a software framework for running Bayesian parameter inference; the CMB is the cosmic microwave background, the early-universe afterglow used as a comparison. · level: research-level

<details><summary>Original abstract</summary>

We present a model-independent likelihood for the Dark Energy Survey Year 6 3x2pt analysis, implemented in Cobaya. It queries the theory code only for distances and the spectra of the fields each observable responds to: the Weyl potential for lensing, density and velocity for clustering and the Newtonian potential for intrinsic alignments. Its defaults reproduce the official pipeline and in LCDM the model-independent options leave the posteriors unchanged, while being faster. We show a worked example beyond LCDM that uses the likelihood to constrain a dark energy fluid with clustering. In this example we find, as expected, that the standard likelihood assumptions can significantly bias the constraints. We then discuss the statistical properties of the posteriors we obtain: their goodness of fit as a whole and in their parts, the compatibility with the calibration priors, their best-measured parameter combinations and their agreement with the cosmic microwave background.

</details>

### [A systematic test of redshift-dependent luminosity evolution in Type Ia supernovae](https://arxiv.org/abs/2612.12937)
*Jian Hu, Chen Wang, Yi Liu et al.* · `astro-ph.CO` · arXiv:2612.12937v1 · relevance 0.15

- **In one sentence**: A systematic test, using public SH0ES and Pantheon+ data with full covariance propagation, of whether the absolute magnitude of Type Ia supernovae drifts or steps with redshift, and how that affects the inferred Hubble constant.
- **In plain words**: Astronomers use exploding stars called Type Ia supernovae as standard lamps to measure how fast the universe is expanding, but two groups disagree on the answer (the "Hubble tension"). One proposed explanation is that these supernovae get intrinsically brighter or dimmer with distance, so this paper checks that idea against public data. It finds no statistically convincing evidence for such a change in the publicly available datasets.
- **Why it matters**: If supernova brightness changed with cosmic distance, it could partly explain the disagreement over the expansion rate, so testing that claim matters. The paper's main message is caution: apparent signals depend heavily on a few very nearby supernovae and on uncertainty in how galaxies move on their own.
- **Background needed**: - Type Ia supernovae: exploding white dwarf stars whose peak brightness is treated as nearly uniform, so their apparent brightness indicates distance.
- Hubble constant (H0): the current expansion rate of the universe, in km/s/Mpc. The "Hubble tension" is the gap between values from nearby distance ladders (SH0ES) and from the early universe.
- Absolute magnitude M_B: the intrinsic brightness used to calibrate supernovae; a redshift-dependent shift would bias distance estimates.
- Redshift (z): a measure of how much light is stretched by cosmic expansion, used as a proxy for distance.
- Pantheon+ and SH0ES: public compilations of supernova data and likelihoods used in the analysis.
- Covariance propagation: carrying through the statistical correlations between measurement errors.
- Peculiar velocity: a galaxy's own motion relative to the smooth expansion; it adds scatter to distance estimates at low redshift.
- Look-elsewhere and multiplicity corrections: adjustments that prevent false positives when many models or cuts are tried.
- Injection test: inserting simulated signals into the data to measure how often a real effect would be detected. · level: research-level

<details><summary>Original abstract</summary>

The possible redshift evolution of the standardized Type Ia supernova absolute magnitude $M_B$ has important implications for the Hubble tension. However, its statistical significance and robustness remain uncertain. We investigate this possibility using the public SH0ES and Pantheon+ likelihood products, with full covariance propagation. For the coupled SH0ES R22 distance ladder ($0.0233<z_{\rm HD}<0.15$), a linear drift yields $\epsilon=-0.14\pm0.24\;\mathrm{mag}\,z^{-1}$ and $H_0=72.80\pm1.08$ km/s/Mpc. These results remain consistent with constant $M_B$ across different redshift cuts and survey subsets. For the Pantheon+ sample ($z_{\rm HD}>0.01$), we test three transition templates: a saturating ramp, an abrupt step, and a delayed ramp. Their low-$H_0$ global optima are strongly influenced by 62 light curves in $0.01<z_{\rm HD}<0.015$. None of the templates reaches statistical significance after look-elsewhere calibration or familywise multiplicity control. Their signals also weaken when the peculiar-velocity dispersion is increased. Injection tests further show limited detection power ($42\%$--$50\%$) at the observed low-redshift transition scales. Within the adopted public data products, we find no significant evidence for $M_B$ evolution. These results highlight the sensitivity of transition signals to nearby supernovae and peculiar-velocity uncertainties. Caution is therefore warranted when invoking supernova luminosity evolution to explain the Hubble tension.

</details>

## Galaxies

### [Measuring Black Hole Spins: Complementary Approaches Across the Electromagnetic and Gravitational-Wave Spectra](https://arxiv.org/abs/2612.13465)
*Alejandro C\'ardenas-Avenda\~no, Javier A. Garc\'ia, Delilah E. A. Gates et al.* · `astro-ph.HE` · arXiv:2612.13465v1 · relevance 0.19

- **In one sentence**: This Editorial introduces a Special Issue comparing black hole spin measurements from X-ray spectroscopy, gravitational waves, and radio interferometry, and discusses where these methods agree, disagree, and what systematics limit them.
- **In plain words**: The paper is an editorial overview of six studies on how fast black holes spin, a property that may reveal how they formed and grew. It compares three observing methods: X-ray light from gas falling into black holes, ripples in space-time (gravitational waves) from merging black holes, and high-resolution radio images of supermassive black holes. The editorial summarizes where the methods seem to agree or differ and which measurement uncertainties currently limit interpretation.
- **Why it matters**: Spin is one of the few basic properties that can link a black hole's origin and history to its surroundings, so combining independent methods could help test how different black hole populations formed. The text is a short overview and does not present new measurements, so its specific conclusions depend on the underlying studies it summarizes.
- **Background needed**: - Black hole spin: how fast a black hole rotates, often given as a dimensionless number between 0 and 1.
- Stellar-mass vs. supermassive black holes: roughly a few to tens of times the Sun's mass versus millions to billions of times.
- X-ray spectroscopy: spin is inferred from the shape of X-ray light emitted by hot gas in an accretion disk, usually assuming a thin, bright disk.
- Gravitational waves: ripples from merging black holes; they constrain the spins of the merging objects and the remnant.
- Effective inspiral spin: a combined spin measure from gravitational-wave signals; its population is reported to peak near zero.
- Very long baseline interferometry (VLBI): linking radio telescopes across the globe to image objects at the scale of the event horizon.
- M87* and Sgr A*: the supermassive black holes at the centers of the galaxy M87 and our Milky Way, respectively.
- Magnetically arrested disk (MAD): a model in which strong magnetic fields build up near the black hole and affect how gas falls in. · level: research-level

<details><summary>Original abstract</summary>

Spin is a fundamental parameter of astrophysical black holes and one of the most informative quantities for linking their formation, growth, and evolution to their surrounding environments. In this Editorial, we introduce the six contributions to this Special Issue and outline why black hole spin matters, what each observational method is sensitive to, where the present measurements appear to agree or differ, and which systematic effects currently limit their interpretation. X-ray spectral analyses constrain spin in stellar-mass and supermassive black holes, typically assuming a geometrically thin, optically thick accretion disk. Gravitational waves constrain component spins and remnant spins in compact-binary mergers. Current observations predominantly sample stellar-mass binaries and already include mergers that produce intermediate-mass remnants. Future instruments will extend spin measurements across a wider intermediate-mass range and to massive black hole binaries. Radio observations, via very long baseline interferometry, have imaged horizon-scale emission and polarization of supermassive black holes surrounded by radiatively inefficient accretion flows. For magnetically arrested disk models, existing observations marginally disfavor low spin values for M87*, and future interferometric arrays are expected to provide tighter constraints on the spins of both M87* and Sgr~A*. X-ray studies often find high spins in accreting black holes, whereas for merging stellar-mass binaries the population distribution of the effective inspiral spin inferred from gravitational waves peaks near zero. Together, these methods can connect the spins of individual black holes to the histories of distinct populations.

</details>

### [Euclid: Data Release 1 (DR1) -- Discovery of new stellar streams in the Milky Way halo](https://arxiv.org/abs/2612.13301)
*M. Pelissier (Univ. Grenoble Alpes, CNRS, Grenoble INP et al.* · `astro-ph.GA` · arXiv:2612.13301v1 · relevance 0.15

- **In one sentence**: Using a matched-filter search on 1400 square degrees of Euclid DR1 southern data in I_E and I_E-H_E, the authors report 10 new Milky Way halo stream candidates, recover five known streams, and extend two.
- **In plain words**: Our galaxy's outer halo contains faint, thin trails of stars torn off from old star clusters and small dwarf galaxies as they were pulled apart by gravity. This paper uses the first public data release from the Euclid space telescope, covering about 1400 square degrees of the southern sky, to search for these trails. The team reports 10 new candidate streams, at distances of roughly 11 to 37 thousand light-years... more precisely 11 to 37 kiloparsecs, along with re-detections of five known streams and extensions of two.
- **Why it matters**: Stellar streams are records of past mergers and of the gravity that shapes the Milky Way, so new detections help map the galaxy's history and its dark matter. The abstract says the candidates are very faint and that only about a tenth of Euclid's final survey area has been used, so the full survey may find many more.
- **Background needed**: - Galactic halo: the diffuse, sparse region of stars and dark matter surrounding the Milky Way's disk.
- Stellar stream: a long, narrow band of stars stripped from a star cluster or dwarf galaxy by tidal forces.
- Globular cluster: a dense, spherical ball of very old stars orbiting a galaxy.
- Matched filter: a detection technique that searches the sky for a faint pattern of known shape, boosting signal over noise.
- Surface brightness (mag per square arcsecond): how bright a faint, spread-out object looks per unit of sky area; larger numbers mean fainter.
- Poisson significance: a statistical measure of how unlikely a detection is to be a random fluctuation in star counts.
- Kiloparsec: about 3,260 light-years; the candidates lie at roughly 36,000 to 120,000 light-years away.
- Euclid: a European Space Agency sky survey telescope; DR1 is its first data release, and I_E and H_E are its optical and near-infrared filters. · level: research-level

<details><summary>Original abstract</summary>

Stellar streams are faint elongated structures consisting of tidal debris from disrupted globular clusters and dwarf galaxies. We report the discovery of 10 new stream candidates in the Milky Way halo, identified through the application of a matched filter to $1400\text{ deg}^2$ of Euclid DR1 southern data in $I_E$ and $I_E-H_E$; we also recover five and extend two known streams. The new candidates lie at distances ranging from 11 to 37 kpc, with Poisson significances between 5.8 and 11.3 and surface brightnesses between 33.5 and 36.1 mag arcsec$^{-2}$ in $I_E$. Some of these may extend known streams, one lies near the Large Magellanic Cloud, and two exhibit kinked tracks. With only a tenth of its final area, Euclid already reveals a population of extremely faint stream candidates, a preview of what the full survey will find.

</details>

## Exoplanets and planetary science

### [Planet formation in binaries](https://arxiv.org/abs/2612.13281)
*Sergei Nayakshin, Luyao Zhang, Clement Baruteau et al.* · `astro-ph.EP` · arXiv:2612.13281v1 · relevance 0.16

- **In one sentence**: This paper argues that gravitational instability, rather than core accretion, can explain planets of all masses in binary star systems, based on 2D hydrodynamical simulations of fragment dynamics and comparisons with observations.
- **In plain words**: Most planet-formation theory was built around single stars, where planets slowly build up from dust and gas over millions of years. This paper asks whether planets in binary (two-star) systems could instead form when a gas disk breaks into clumps that collapse under their own gravity, and whether this can explain planets of many sizes. The authors report simulations of such clumps in single and binary stars, and say the predictions match observations, though the text gives few quantitative details.
- **Why it matters**: Planet formation in binaries is a test case for which formation theory is right, since the two theories make different predictions about which planets should exist in tight versus wide binaries. The paper's claims are the authors' own and rely on simulations and selected observed systems, so they should be read as a proposal to be tested, not settled.
- **Background needed**: - Core accretion: the standard theory where a solid core grows slowly from dust and then gathers gas.
- Gravitational instability (GI): a gas disk that is cold and dense enough can clump directly into bound objects under its own gravity, which can happen faster.
- Binary star: two stars orbiting each other; "tight" here means separated by about 15 au, roughly the distance from the Sun to Uranus's orbit scale; "wide" means tens of au or more.
- Brown dwarf: an object too massive to be a planet in the usual sense but too light to sustain hydrogen fusion like a star.
- Hydrodynamical simulation: a computer model of how gas flows under gravity and pressure.
- Circumbinary planet: a planet orbiting both stars of a binary.
- Kuiper (1951) proposed that smaller planets could be left over from disrupted gravitational clumps. · level: research-level

<details><summary>Original abstract</summary>

Developed for single stars, Core Accretion theory posits that planets grow over Millions of years in dynamically cold near circular orbits. We have recently detailed how gas giants and Brown Dwarfs (BDs) may form in violent environments of tight binary systems by Gravitational Instability (GI). Here we argue that GI can explain all types of planets in binaries. In 1951, Gerard Kuiper hypothesised that planets smaller than Jupiter are remnants of tidally disrupted GI fragments. Simulations of planet formation in single stars confirmed Kuiper's hypothesis viability but did not yield robust discriminants from Core Accretion. We perform 2D hydrodynamical simulations of GI fragment dynamics during growth of single and binary stars. Our models include treatment of fragment internal evolution, and can produce planets of all masses within binaries as tight as 15 au naturally. Our simulations predict that, in tight binaries, smaller planets must be smaller, gas giants more massive, and the intermediate mass (of order 10 Earth masses) planets must be exceedingly rare. Furthermore, GI-made planets must be partially suppressed in tight binaries but over-abundant in wide binaries. We show that observations are consistent with these predictions, and point out examples of observed systems where alternatives to GI are firmly excluded. Our simulations also yield circumbinary planets around binaries wider than tens of au. Observations of planets/BDs in binary systems with TESS, GAIA, ROMAN, and other telescopes will constrain the inner workings of GI and finally turn it into a predictive theory of planet formation.

</details>

### [PDS70: A Scaled Version of the Early Solar System](https://arxiv.org/abs/2612.13102)
*Rogerio Deienno, Alessandro Morbidelli, David Nesvorny* · `astro-ph.EP` · arXiv:2612.13102v1 · relevance 0.16

- **In one sentence**: N-body simulations of terrestrial planet accretion in two isolated non-carbonaceous rings, tracking collisional dust production and comparing the resulting inner-disk dust mass with ALMA estimates for the PDS 70 system.
- **In plain words**: This paper asks whether the young Solar System, while it was still a disk of gas and dust around the Sun, would look similar to PDS 70, a young star with a disk that has a large gap and two giant planets. The authors simulated how rocky planet embryos and small bodies collide and grind up material inside the inner disk. They report that these collisions could keep a steady supply of dust, with a dust mass in the range that observations of PDS 70's inner disk suggest.
- **Why it matters**: It offers a concrete way to connect a model of how our own planets formed with a specific observed system, which may help test those models. The text does not show how strongly the match constrains the model, and it rests on simulation assumptions such as isolating the rings from outer material.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- ALMA: the Atacama Large Millimeter/submillimeter Array, a radio telescope that images dust in these disks.
- PDS 70: a young star with a large gap in its disk and two known giant planets.
- Non-carbonaceous (NC) vs carbonaceous (CC) reservoirs: meteorite-based evidence suggests the early Solar System had distinct compositional zones; the inner rocky region is NC, the outer region CC.
- Embryos and planetesimals: growing rocky bodies and smaller building blocks; their collisions produce dust.
- N-body simulation: a computer model that tracks the gravity and motion of many bodies over time.
- Au (astronomical unit): the Earth-Sun distance, about 150 million km.
- Dust lifetime: how long dust grains survive before being removed by gas drag, collisions or drift. · level: research-level

<details><summary>Original abstract</summary>

High-resolution ALMA observations reveal that ringed structures are common in protoplanetary disks, suggesting that planet formation proceeds in spatially discrete reservoirs. Cosmochemical and dynamical constraints indicate that the solar system followed this pattern, with two chemically distinct non-carbonaceous (NC) rings in the terrestrial planet region$-$both interior to $\approx$ 2 au$-$and at least one exterior carbonaceous (CC) reservoir from which the giant planets formed. Building on recent models that reproduce the terrestrial planets' masses and orbits via convergent migration in a MHD wind-depleted disk, we follow this two-source NC-ring framework to quantify dust production during terrestrial planet accretion. We perform N-body simulations of accretion during the protoplanetary disk phase while modeling collisional fragmentation and assuming that the NC rings were isolated from an influx of outer-CC solids. We find that collisions between growing embryos and planetesimals generate a sustained steady-state population of dust at median rates of 0.03$-$0.14 M$_{\oplus}$ My$^{-1}$ (up to 0.13$-$0.34 M$_{\oplus}$ My$^{-1}$). Estimates of dust dynamical lifetime further indicate that the steady-state of dust mass expected to survive in the system over million year timescale could reach 0.01$-$0.03 M$_{\oplus}$, closely matching estimates of the lower boundary of dust mass in the inner disk of the protoplanetary system PDS 70 (0.04$-$0.31 M$_{\oplus}$). This provides evidence that the young solar system, in its protoplanetary disk phase, would broadly appear to ALMA as a collisionally generated dusty inner disk inside a broad disk cavity opened by two giant planets, thus making PDS 70 a scaled version of our early solar system.

</details>

## High-energy astrophysics

### [Comment on "The dark companion of J0008+0128 need not be a supermassive neutron star"](https://arxiv.org/abs/2612.12685)
*Xinlin Zhao, Song Wang, Xiaohong Yang et al.* · `astro-ph.SR` · arXiv:2612.12685v1 · relevance 0.24

- **In one sentence**: A comment disputing Stevenson (2026) argues that the dark companion of the giant star system J0008+0128 is still plausibly a supermassive neutron star, using APOKASC-3 calibration and joint Gaia DR4 astrometry plus radial-velocity fitting.
- **In plain words**: A distant star system called J0008+0128 has an invisible companion that could be an unusually heavy neutron star, the dense collapsed core of a dead star. A earlier paper argued the companion need not be that heavy. This comment re-checks the mass of the visible giant star and fits the motion of the system, and concludes the companion's mass is most likely about twice the Sun's.
- **Why it matters**: Whether an object this massive is a neutron star or something else matters for how dense matter can get, but the text reports only one system and a mass estimate with a range, so its weight rests on the fit's assumptions. It is a specific back-and-forth between two analyses rather than a broad new finding.
- **Background needed**: - Neutron star: the collapsed core left after a massive star explodes; normally about 1.4 times the Sun's mass, so a "supermassive" one would be well above that.
- Dark companion: an object orbiting a visible star that gives off no light we can see, identified by how the visible star wobbles.
- Radial velocity (RV): how fast a star moves toward or away from us, measured from Doppler shifts of its light.
- Astrometry: precise measurement of a star's position on the sky over time; Gaia is the space telescope doing this, and DR4 is its upcoming data release.
- Inclination: the tilt of an orbit relative to our line of sight; it sets how much the companion's true mass exceeds the minimum inferred from RV alone.
- APOKASC-3: a catalogue of giant stars with well-measured surface temperature, gravity and composition, used here to calibrate mass estimates.
- DistMass: a method that estimates a star's mass from its distance and brightness; the comment says it underestimates giant masses. · level: research-level

<details><summary>Original abstract</summary>

Recently, Stevenson (2026) suggested that the dark companion of J0008+0128 need not be a supermassive neutron star. In this comment, we present a more comprehensive analysis of the masses of the visible star and the neutron star in J0008+0128. Based on the APOKASC-3 sample, we find that DistMass, as used by Stevenson (2026), systematically underestimates the masses of giants. Therefore, for an individual giant, the gravitational mass derived from well-calibrated atmospheric parameters is more reliable than the DistMass estimate. In addition, using the {\it Gaia} DR4 epoch astrometry, we performed a joint fit of the astrometric and RV data, obtaining an inclination of $\sim$94$^{\rm o}$ and a neutron star mass of $1.7$--$2.5\,M_{\odot}$, with a best estimate of $2\pm0.1\,M_{\odot}$. Consequently, J0008+0128 remains a strong candidate for hosting a supermassive neutron star.

</details>

### [High-Energy Neutrino Signatures of Cosmic-Ray Transport in Galaxy Clusters](https://arxiv.org/abs/2612.13571)
*S. Adduci Faria, R. Alves Batista, E. M. de Gouveia Dal Pino* · `astro-ph.HE` · arXiv:2612.13571v1 · relevance 0.21

- **In one sentence**: A numerical study of how cosmic rays diffuse through galaxy clusters with different dynamical states, comparing a central injection source against sources traced by the intracluster gas, and how each setup shapes the resulting high-energy neutrino flux.
- **In plain words**: This paper looks at very energetic particles called cosmic rays moving through huge clusters of galaxies. The authors simulated how these particles spread out in clusters at different stages of their history and asked where they were injected. They found that putting the particle sources at the cluster centre yields about four times more neutrinos than spreading the sources in proportion to the gas, even when the total injected power is the same.
- **Why it matters**: It suggests that where cosmic rays are injected, and the gas they pass through, matter as much as how much energy they carry, which is useful for interpreting future neutrino and gamma-ray maps of clusters. The text does not say how these predictions compare with actual neutrino observations, so the practical link is uncertain.
- **Background needed**: - Cosmic rays: fast-moving charged particles, mostly protons, arriving from space.
- Neutrinos: nearly massless, electrically neutral particles that pass through matter easily; they are made when cosmic rays collide with gas.
- Galaxy cluster: the largest gravitationally bound objects, containing hot, thin gas (the intracluster medium) and dark matter.
- Dynamical state: whether a cluster is relaxed (settled), merging with another, or just after a merger.
- Diffusive transport: particles scattering off magnetic-field irregularities and spreading out in a random-walk-like way.
- Differential neutrino flux: how many neutrinos arrive per unit area, time and energy, as a function of energy.
- Simulation-based study: results come from numerical models with assumed inputs, not direct observations. · level: research-level

<details><summary>Original abstract</summary>

Galaxy clusters stand out as natural laboratories for studying the acceleration and propagation of high-energy cosmic rays. These environments host large-scale shocks and turbulence capable of accelerating cosmic rays to very high energies, while their size and magnetic fields can confine these particles for long periods. This confinement allows cosmic rays to interact with the intracluster gas and produce high-energy neutrinos and gamma rays. In this work, we numerically investigate the diffusive transport of cosmic rays in galaxy clusters with different dynamical states and compare two spatial distributions of sources: a central source and sources distributed in proportion to the baryon density of the intracluster medium. We find that, for the same total injected cosmic-ray luminosity, the central-source configuration produces a differential neutrino flux approximately four times that of the extended-source configuration within the same environment. The projected intensity maps and angular distributions of the flux further show that configurations with comparable production levels can nevertheless exhibit distinct spatial distributions. Among the systems with extended sources, the neutrino flux is higher in the relaxed cluster, while the spectra have similar shapes in all three environments. The merging and post-merger systems produce comparable fluxes but differ in the spatial and angular distributions of the emission. Our results show that neutrino production depends not only on the power injected into cosmic rays, but also on where within the cluster these particles are injected and on the properties of the gas they traverse during transport.

</details>

## Stars and the Sun

### [Little red dots and N/O rich AGN: the concomitant evolution of a surrounding Nuclear Star Cluster and its AGB stellar winds and dust](https://arxiv.org/abs/2612.11943)
*F. D'Antona, F. Dell'Agli, P. Ventura et al.* · `astro-ph.GA` · arXiv:2612.11943v1 · relevance 0.14

- **In one sentence**: A theoretical proposal that little red dots (compact, reddened early-universe galaxies with accreting black holes) may trace a phase in which a nuclear star cluster's AGB star winds supply the neutral gas and dust, with N-rich, Al-Mg-anticorrelated chemistry explained by hot bottom burning at about [Fe/H] of -2.5.
- **In plain words**: Some very distant, compact galaxies called "little red dots" show unusual chemical fingerprints, such as high nitrogen relative to oxygen and an aluminium-magnesium pattern like that seen in old star clusters. This paper argues that these fingerprints can be explained by gas shed from aging, massive stars in a dense star cluster around a growing black hole. It also proposes that the way carbon builds up in that gas could set how long the little red dot phase lasts, about 300 million years after the last burst of star formation.
- **Why it matters**: If the chemistry and dust picture holds, it would link the growth of black holes in the early universe to the nucleosynthesis that also shaped globular clusters, offering a possible explanation for the dust and gas seen around these objects. The text is a model-based argument, and the claimed Al-Mg detection is described as only provisional ("if confirmed"), so the link should be treated as a hypothesis.
- **Background needed**: - Little red dots (LRDs): compact, red-looking objects seen in the early universe, thought possibly to host growing supermassive black holes.
- AGN: active galactic nucleus, a black hole actively pulling in gas and shining brightly.
- Nuclear star cluster (NSC): a dense cluster of stars at the centre of a galaxy.
- AGB stars: aging, bright, cool stars that lose gas in slow winds and are a major source of dust and processed elements.
- Hot bottom burning: nuclear reactions at the base of the outer envelope of massive AGB stars that convert carbon and oxygen into nitrogen and change the Al and Mg levels.
- Abundances and [Fe/H]: the proportion of elements heavier than helium in a star or gas; [Fe/H] = -2.5 means about 1/300 of the solar iron content.
- N/O ratio and Al-Mg anticorrelation: chemical signatures of proton-capture processing, also seen in second-generation stars in globular clusters.
- Redshift z about 7: a look back to roughly 13 billion years ago, when the universe was under 1 billion years old. · level: research-level

<details><summary>Original abstract</summary>

Signatures of extreme proton-capture processing in the spectra of high-z systems evoke processing sites similar to those acting during the formation of the second population stars in galactic globular clusters (GC). A high N/O traces these reactions in some galaxies at high redshift and in a fraction of little red dots (LRD), but the recent detection of an Al - Mg anti correlation in four very low metallicity LRDs at z about 7, if confirmed, provides stronger evidence of the connection with nucleosynthesis sites alike those in forming GC. We show that these anomalous abundances are consistent with the nucleosynthesis in the envelopes of massive asymptotic giant branch (AGB) stars at [Fe/H] about -2.5. The coevolution of a nuclear star cluster (NSC) with its central accreting supermassive black hole (SMBH) predicts that these systems collect N-rich gas, processed by hot bottom burning, lost in low velocity winds by the AGB stars of the NSC. This simple scenario helps to identify the source of both the neutral gas and dust necessary to reproduce the spectral shape in models in which LRDs trace a phase of accreting SMBH evolution seen through an equatorial neutral dense gas and dust structure. The evolution of the carbon abundance in the composition of the AGB ejecta in evolving NSC systems may be the key element of the end of the LRDs stage, fixing its whole timescales to about 300 Myr from the last star formation burst.

</details>

### [HD 155358: A Metal-poor Star's Quest for a Home in the Milky Way](https://arxiv.org/abs/2612.11883)
*Deniz Cennet \c{C}{\i}nar, Sel\c{c}uk Bilir, Timur \c{S}ahin et al.* · `astro-ph.GA` · arXiv:2612.11883v1 · relevance 0.09

- **In one sentence**: A spectroscopic, astrometric and orbital characterisation of the metal-poor, high-proper-motion star HD 155358, which finds thick-disk membership and a tentative dynamical link to the bulge globular cluster NGC 5927.
- **In plain words**: This paper studies a single nearby star, HD 155358, to work out where it came from in our galaxy. The authors measured its temperature, composition and age from starlight, then traced its orbit backward in time to see whether it once passed near a known star cluster. They report that it likely belongs to the galaxy's "thick disk" and has a strong, though not certain, link to the cluster NGC 5927.
- **Why it matters**: Stars that may have escaped from globular clusters help astronomers piece together how the Milky Way's halo and disk were built. The authors themselves say the cluster link is only a candidate and not a calibrated probability, so it should be treated as a suggestion to be checked rather than a settled origin.
- **Background needed**: - Metallicity: in astronomy, any element heavier than helium; "[Fe/H] = -0.59" means the star has about a quarter of the iron of the Sun, so it is metal-poor.
- Effective temperature (about 5920 K here) and surface gravity (log g) describe a star's surface heat and how compact it is.
- Thick disk: an older, more puffed-up, metal-poorer population of stars around the galactic plane, distinct from the thin disk where the Sun sits.
- Globular cluster: a dense, old ball of hundreds of thousands of stars orbiting the galaxy; stars can drift away from them over time.
- Proper motion and Gaia: the apparent sideways drift of a star across the sky, measured precisely by the Gaia satellite; combined with distance and velocity it gives the star's orbit.
- Spectroscopy: splitting starlight into its colours to read off temperature and chemical composition.
- MCMC isochrone fitting: a statistical method that matches a star's brightness and colour to theoretical models of stellar ageing to estimate age. · level: research-level

<details><summary>Original abstract</summary>

In this study, we present a detailed astrophysical and kinematic characterisation of the high-proper-motion star HD 155358 to investigate its possible Galactic origins. By combining ground-based high-resolution spectroscopy obtained with the NARVAL high-resolution spectropolarimeter, precise astrometric and photometric data from Gaia Data Release 3, and Spectral Energy Distribution modelling, we determine the star's fundamental parameters. Our Local Thermodynamic Equilibrium spectral analysis, complemented by MCMC-based isochrone fitting, yields an effective temperature of $T_{\mathrm{eff}} = 5920 \pm 105$ K, a surface gravity of $\log g = 4.23 \pm 0.20$ cgs, a metallicity of $[\mathrm{Fe/H}] = -0.59 \pm 0.09$ dex, and an age of $12.05 \pm 0.70$ Gyr. Based on its combined kinematic, orbital, and chemical properties, HD 155358 is consistent with the Galactic thick-disk population. To investigate its dynamical history, we integrated the stellar orbit backward in time and examined potential encounters with Galactic globular clusters. Our analysis reveals a strong spatial ($P(\theta) = 95\%$) and kinematic ($P(v) = 86\%$) association with the bulge globular cluster NGC 5927. The combined spatial and kinematic association measure of $82\%$ identifies NGC 5927 as the strongest dynamical candidate among the examined clusters. However, this value does not represent a formally calibrated probability of common origin, and the possible association should be interpreted with caution. These findings highlight the potential contribution of globular cluster escapees to the Galactic field-star population.

</details>

## Chemical physics

### [Quantum number based machine learning of observables](https://arxiv.org/abs/2612.13271)
*Thomas Schnake, Alastair J. A. Price, O. Anatole von Lilienfeld* · `physics.chem-ph` · arXiv:2612.13271v1 · relevance 0.13

- **In one sentence**: The paper proposes symmetry-based quantum numbers (SQNs) to label diabatic electronic states so that machine-learning models can predict energies and forces across state crossings, and reports error reductions in several test systems.
- **In plain words**: Molecules and materials often have properties that jump or bend sharply when two quantum states cross, which makes them hard for machine learning models to predict smoothly. The authors use labels taken from the symmetry of each state, called quantum numbers, to keep track of which state is which, instead of relying on wavefunction overlap calculations that are costly and sometimes ill-defined. Adding these labels to a mixture-of-experts style model reduced prediction errors, according to the authors, across the test cases they describe.
- **Why it matters**: Learned models of quantum chemistry are increasingly used to replace expensive calculations, and handling state crossings is a known obstacle. The text reports large error reductions on a particle-in-a-box problem, benzene and BN-doped derivatives, and a cis-2-butene reaction path, but the abstract gives only a summary, so how broadly the approach generalises is not established here.
- **Background needed**: - Schrödinger equation: the basic equation whose solutions give a system's allowed energy states and wavefunctions.
- Quantum numbers: labels (often from symmetry) that identify each solution.
- Diabatic states: idealised electronic states that keep their identity through a crossing, as opposed to adiabatic states that swap character and produce kinks.
- Machine learning potentials: models trained on calculated energies and forces to predict them quickly for new geometries.
- Expert mixture models: systems that route each input to specialised sub-models.
- Wavefunction overlap tracking: a standard but expensive way to follow a state through changing geometry. · level: research-level

<details><summary>Original abstract</summary>

Quantum numbers specify the various solutions to Schr\"odinger's equation. Yet their use in common machine learning (ML) electronic ground-state models has remained elusive despite molecular and materials properties exhibiting kinks or discontinuities whenever diabatic quantum states cross spontaneously. We introduce symmetry-based quantum numbers (SQN) in order to identify diabatic states which render the prediction of quantum properties learnable by virtue of guaranteed smoothness. Molecular energies and forces along relevant distortion vectors can be tracked more effectively with SQNs than with more conventional complex, costly, and sometimes ill-defined wavefunction overlap tracking. Inclusion of SQN in expert mixture ML models reduces prediction errors by several orders of magnitude across various downstream learning tasks. We demonstrate the applicability of this approach for excited states of a particle in a box, for molecular orbital energies and forces in benzene and its BN-doped derivatives, and for ground and excited states along the [2+2] condensation reaction path of cis-2-butene.

</details>

### [cp2k-rs: Easy, idiomatic Rust and Python access to CP2K and its electronic-structure quantities](https://arxiv.org/abs/2612.13326)
*Nils Holle, Riccardo Mazzarello, Thomas D. K\"uhne et al.* · `cond-mat.mtrl-sci` · arXiv:2612.13326v1 · relevance 0.13

- **In one sentence**: cp2k-rs is a Rust library with Python bindings and an ASE calculator that wraps the CP2K atomistic simulation package, making it easier to install and run, and exposing electronic-structure quantities such as electron density, orbital coefficients, HOMO-LUMO gaps, atomic charges, and overlap and Kohn-Sham matrices at Gamma and arbitrary k-points.
- **In plain words**: CP2K is a widely used free program for simulating how atoms and molecules behave, but it is hard for newcomers to install and use. This paper describes cp2k-rs, a wrapper that can be installed with one pip command and that gives Python and Rust programs direct access to CP2K's results, including internal electronic quantities that normally require editing CP2K's own code. The text describes what the tool offers; it does not report new scientific findings or benchmarks.
- **Why it matters**: The main value is practical: it lowers the barrier to using a large simulation package and gives scripted access to quantities that would otherwise need changes to the source code. Its impact on research outcomes is not shown in the text, which contains no performance or validation results.
- **Background needed**: - Atomistic simulation: computing how atoms move and interact using physics-based models.
- Density functional theory (DFT): a common quantum-mechanical method for estimating electron distribution and energy in molecules and solids.
- Electron density and molecular orbitals: descriptions of where electrons are likely to be and the wavefunctions they occupy.
- HOMO-LUMO gap: the energy difference between the highest occupied and lowest unoccupied orbitals, related to how a material absorbs light and conducts electricity.
- k-points: sample points in the reciprocal space of a periodic crystal, used to model repeating solids.
- ASE (Atomic Simulation Environment): a Python toolkit that gives a common interface to many simulation codes.
- Rust and Python bindings (PyO3): Rust is a programming language valued for memory safety; bindings let Python call Rust code. · level: intermediate

<details><summary>Original abstract</summary>

CP2K is a widely used open-source package for atomistic simulation, ranging from density functional theory and post-Hartree-Fock methods to tight binding, classical force fields and QM/MM. However, this breadth comes with demanding installation and usage, in particular for newcomers. Here, we present cp2k-rs, a safe, native Rust interface to CP2K together with Python bindings built with PyO3 and an Atomic Simulation Environment (ASE) calculator. It installs through a single pip command, fetches a pre-built, self-contained worker binary on first use, and requires only a minimal set of system libraries. As CP2K runs in this separate worker, its failures become typed errors in the calling program. Beyond energies, forces, and the stress tensor, cp2k-rs exposes derived electronic-structure quantities: the electron density, molecular-orbital coefficients, HOMO-LUMO gaps, atomic charges, and the atomic-orbital overlap and Kohn-Sham matrices, at Gamma and at arbitrary k-points. It thus lowers the entry barrier for newcomers while giving experienced users a scriptable route to quantities that would otherwise require modifying CP2K itself.

</details>

## Materials science

### [Machine-Learning-Accelerated Crystal Structure Prediction of the Chalcohalide CuBiSeCl$_2$: Competing Phases and Optoelectronic Properties](https://arxiv.org/abs/2612.13390)
*Ibrahim Buba Garba, Frew Gashaw Asefa, Saadi Chabane et al.* · `cond-mat.mtrl-sci` · arXiv:2612.13390v1 · relevance 0.20

- **In one sentence**: Using a foundation machine-learning interatomic potential for symmetry-constrained random crystal structure prediction, followed by DFT validation, the authors map the polymorph landscape of the recently synthesized chalcohalide CuBiSeCl2 and report eight new low-energy phases with candidate optoelectronic and Rashba spin-splitting properties.
- **In plain words**: The paper looks at CuBiSeCl2, a lead-free material that might absorb sunlight or be used in spin-based electronics. The authors used a machine-learning model to search for many possible arrangements of its atoms, and found the one already made in the lab plus eight new arrangements with similar energy. Computer calculations suggest a few of these new arrangements could be useful for solar cells or spintronics.
- **Why it matters**: Lead-free absorbers are an active search area for solar and optoelectronic materials, and the paper shows a faster way to scan candidate structures. The results are computational predictions only, based on the text, so whether these phases can be made and perform as predicted remains untested here.
- **Background needed**: - Chalcohalide: a compound containing a chalcogen (sulfur, selenium or tellurium group) and a halogen (such as chlorine).
- Polymorph: the same chemical composition arranged in different crystal structures, which can have different properties.
- Crystal structure prediction (CSP): computer search for likely stable atomic arrangements.
- Machine-learning interatomic potential: a trained model that estimates the energy of an atomic arrangement much faster than full quantum calculations.
- Density functional theory (DFT): a standard quantum-mechanical method used here to check the predicted structures.
- Band gap: the energy needed for a material to conduct electricity or absorb light; direct vs. indirect gaps affect how efficiently light is absorbed.
- Rashba spin splitting: a effect where electron spin energy levels split in materials lacking inversion symmetry, relevant to spintronics.
- Lone pair: a pair of electrons on Bi3+ that is not shared in bonding and distorts the local structure. · level: research-level

<details><summary>Original abstract</summary>

Metal chalcohalides are emerging as lead-free absorber materials for optoelectronic applications owing to their tunable band gaps and chemical stability. In mixed-cation systems such as CuBiSeCl$_2$, the stereo chemically active Bi$^{3+}$ lone pair and Cu$^{+}$ delocalisation make many local coordination environments energetically accessible, resulting in a complex and largely unexplored polymorph landscape. Here we combine symmetry-constrained random crystal structure prediction (CSP) using a foundation machine-learning interatomic potential with density functional theory validation to map this landscape for the recently synthesized CuBiSeCl$_2$. This framework recovers the experimental $Pnma$ phase and identifies eight previously unreported low-energy polymorphs within 100~meV/atom. Among these, the $Cmc2_1$ and $P2_12_12_1$ phases with direct, and indirect band gaps of 1.22 and 1.10~eV, respectively, with symmetry-allowed band-edge transitions, and optical absorption in the visible range, making them promising photovoltaic absorber candidates. The polar $P3m1$ phase shows sizable Rashba spin splitting at both the valence and conduction band edges, with sizeable $\alpha_R = 1.71$~eV\,\AA\ at the VBM, suggesting potential for spintronic applications. These results demonstrate that machine-learning-accelerated structure prediction can efficiently uncover functional chalcohalide polymorphs for optoelectronic and spintronic applications.

</details>

### [Thermodynamic indicators of electronic chirality and gyrotropy](https://arxiv.org/abs/2612.12160)
*Hiroaki Kusunose, Yuki Yanagi* · `cond-mat.mtrl-sci` · arXiv:2612.12160v1 · relevance 0.11

- **In one sentence**: The paper derives thermodynamic indicators of electronic chirality and gyrotropy from the static electromagnetic kernel, identifying them with the pseudoscalar and traceless parts of a third-order-in-wave-vector axial tensor conjugate to current helicity, with Bloch-state formulas and a tight-binding demonstration.
- **In plain words**: This work is about how to measure, in a theoretical sense, whether the electrons in a material have a "handedness" (chirality), like a left or right glove, and how strongly the material responds to light in a direction-dependent way (gyrotropy). The authors derive quantities from the static electromagnetic response of the electrons, meaning how they react to a slowly varying magnetic field with no time dependence. They give formulas that can be computed from electron band structures and check them on a simple tight-binding model, a standard simplified model of electrons in a crystal.
- **Why it matters**: Chirality in electronic systems is hard to quantify with a single agreed-upon number, so a thermodynamic indicator that can be computed from first-principles calculations could help compare materials. The text does not state specific applications or experimental results, so any link to particular devices or phenomena is unconfirmed here.
- **Background needed**: - Chirality: a property of an object that cannot be superimposed on its mirror image, like a hand.
- Gyrotropy: a material's direction-dependent optical response, where rotating the polarization of light depends on its propagation direction.
- Static electromagnetic kernel: the response function describing how electrons respond to a static, spatially varying electromagnetic field, expanded in powers of the wave vector (a measure of spatial variation).
- Current helicity: the correlation between an electric current's circulation and the magnetic field it produces.
- Time-reversal-even: the quantity does not change sign when time is run backward.
- Bloch states: the quantum wavefunctions of electrons in a periodic crystal.
- Tight-binding model: a simplified model where electrons hop between neighboring atomic sites.
- First-principles calculation: computing material properties directly from quantum mechanics without fitted parameters. · level: research-level

<details><summary>Original abstract</summary>

We derive thermodynamic indicators of electronic chirality and gyrotropy from the static electromagnetic kernel. At third order in the wave vector, it yields a gauge-invariant, time-reversal-even axial tensor whose pseudoscalar and traceless parts are the indicators of chirality and gyrotropy, conjugate to the current helicity, i.e., the static correlation between the magnetization current and the magnetic field. We give Bloch-state expressions suitable for first-principles calculations, clarify the molecular limit, and demonstrate the indicators in a tight-binding model.

</details>

## Soft matter and polymers

### [Beyond Additivity: Mean-Field Kinetic Theory of Multi-body Interactions in Active Matter](https://arxiv.org/abs/2612.13029)
*Arabinda Bera, Horst-Holger Boltz, Thomas Ihle* · `cond-mat.soft` · arXiv:2612.13029v1 · relevance 0.13

- **In one sentence**: A mean-field kinetic theory is derived for 2D self-propelled particles whose alignment is normalized by local neighbor number, yielding a density-dependent effective coupling and a flocking threshold that differs from additive models.
- **In plain words**: This paper studies how a group of self-propelled particles, such as moving animals or microswimmers, lines up its headings when each particle's response to neighbors levels off as more neighbors are added. The authors build a simplified statistical description of the whole group's behavior instead of tracking every individual. They report that their description matches simulations well when random jostling is strong, and that the density at which the group starts moving in a common direction shifts with the typical number of neighbors.
- **Why it matters**: Biological groups often respond to neighbors in a saturating way rather than simply adding up their effects, so a theory that handles this case is relevant to collective animal motion and active matter. The text does not establish applications beyond the model studied, and its claims are limited to the mean-field, two-dimensional setting it describes.
- **Background needed**: - Active matter: systems of particles that consume energy to move on their own, such as flocking birds, swimming bacteria, or synthetic microswimmers.
- Alignment interaction: a rule where each particle turns to match the average heading of its neighbors.
- Additive vs. normalized interactions: additive models sum each neighbor's influence; normalized ones divide by the number of neighbors, so the total effect levels off in crowded groups.
- Kinetic theory / Fokker–Planck equation: a way to describe how the probability distribution of particle positions and headings evolves over time, rather than following each particle.
- Molecular chaos (mean-field assumption): treats particles as uncorrelated with one another, so the group can be summarized by an average.
- Flocking transition: the point where disordered motion gives way to coordinated collective motion.
- Linear stability analysis: checks whether small disturbances to a uniform moving state grow or fade. · level: research-level

<details><summary>Original abstract</summary>

In biological active matter, orientational responses to neighbors can saturate, motivating non-additive interactions normalized by the instantaneous neighbor number. This constitutes a type of non-additive interaction that poses a substantial challenge to the kinetic theory of complex fluids. We derive a mean-field kinetic equation for a two-dimensional continuous-time model of self-propelled particles with degree-normalized alignment interactions by organizing the N -particle Fokker--Planck interaction term into fixed-neighbor-number classes before applying molecular chaos. This gives rise to an effective coupling that depends on the mean occupancy formalizing the cross-over to intuitive limits at low and high densities. We show that the transient relaxation behavior agrees quantitatively with agent-based simulations in parameter regions where molecular chaos is expected to hold, in particular at high rotational noise. For the flocking transition, we extend the previously reported high-density threshold to finite neighbor number, with simulations reproducing the overall crossover. A linear stability analysis of the homogeneous ordered state shows that, in reduced units, the normalization enters only through the logarithmic derivative of the effective coupling with respect to density. The long-wavelength instability of additive models is therefore independent of density, whereas for normalized interactions the unstable window shrinks with increasing density, so that the two cannot be mapped onto each other even at the mean-field level.

</details>

### [Transient Flows Reverse How Polymer Extensibility Controls Drop Breakup](https://arxiv.org/abs/2612.12800)
*Yuan Yu, Yaolong Yu, Yanhui Ding et al.* · `physics.flu-dyn` · arXiv:2612.12800v1 · relevance 0.11

- **In one sentence**: In transient three-dimensional eddy flows, lowering polymer chain extensibility b from 256 to 16 is reported to speed up capillary pinch-off yet more than double the critical Weber number, reversing the slow-thinning rule at identical linear viscoelasticity.
- **In plain words**: This paper looks at how a stretchy polymer in a liquid decides whether a thin thread of that liquid snaps into droplets. Usually, polymers whose chains can stretch further hold threads together longest when the liquid thins slowly. The authors report that under fast, swirling flows the rule flips: chains that stretch less resist breakup more, because they lock in place while the thread is still thick.
- **Why it matters**: The result matters for choosing additives in sprays, inkjet printing and emulsions, where the usual rule of thumb may fail under fast flow. The text does not show how broadly the reversal holds beyond the conditions studied, so its wider applicability is uncertain.
- **Background needed**: - Polymers: long chain molecules; "extensibility" b is how far a chain can stretch before it becomes stiff and resists further stretching.
- Capillary thinning and pinch-off: a liquid thread narrows under surface tension until it breaks into droplets.
- Linear viscoelasticity: a liquid's stretchy-and-viscous response to small deformations; the paper says both polymer types match here, so differences come from large deformations.
- Weber number: ratio of inertial (flow) forces to surface tension; a higher critical value means the drop resists breakup more.
- Finite strain locking: once a chain is stretched near its limit, it stops deforming and behaves like a rigid rod.
- Beads-on-a-string: a thread with droplet-like beads strung along thin filaments, which can persist before breaking. · level: research-level

<details><summary>Original abstract</summary>

In slow capillary thinning, more extensible polymer chains sustain filaments longest, guiding additive selection in sprays, printing, and emulsions. Here we show that transient flows reverse this rule at identical linear viscoelasticity. Lowering chain extensibility $b$ from 256 to 16 hastens capillary pinch-off yet more than doubles the critical Weber number in fast three-dimensional eddies, as finite strain locks less extensible chains while the neck is thick. Early locking opens an arrested beads-on-a-string regime where recoiling filaments return elastic energy below the drop scale.

</details>

## AI for chemistry and materials

### [RiboLoop: A parameter-efficient and interpretable RNA foundation Model](https://arxiv.org/abs/2612.12434)
*Jiahao Zhang (Fakhri), Shiyu Jiang (Fakhri), Xinyue Xu (Fakhri) et al.* · `q-bio.BM` · arXiv:2612.12434v1 · relevance 0.31

- **In one sentence**: RiboLoop is a parameter-efficient RNA foundation model that reuses shared Transformer layers across repeated loops, benchmarked on RNA activity, structure, protein-binding and splicing tasks, with sparse autoencoder and per-loop analyses of what it learns.
- **In plain words**: Scientists are training large AI models on RNA sequences, the molecules that carry genetic information and perform many cellular jobs, without labels, so the models can later predict things like how RNA folds and what it binds to. This paper presents RiboLoop, a family of such models that runs the same layers several times in a loop, which adds computing depth without adding more parameters. The authors report that it ranked near the top on many RNA tests, and that its best version matched or beat a much larger model, Evo 2 (40B), while using about 1/260 as many parameters.
- **Why it matters**: Getting strong RNA predictions from a much smaller model could make such tools cheaper to run and easier to study, which matters for RNA-targeted drug and therapy design. The loop-by-loop analysis is also a possible way to see how structure and function information build up inside a model, though the text alone does not show how well these findings hold beyond the reported benchmarks.
- **Background needed**: - RNA: a single-stranded molecule made from four bases; its shape (secondary structure) and binding partners determine its function.
- Foundation model: a large AI model pretrained on unlabeled data, then adapted to specific tasks.
- Transformer: a neural network architecture that processes sequences by letting each position attend to others.
- Parameters: the adjustable numbers inside a model; fewer parameters means a smaller, cheaper model.
- Zero-shot prediction: making predictions without any task-specific training.
- Frozen representations with small predictors: the big model's internal features are kept fixed, and only a small add-on model is trained on them.
- Sparse autoencoder: a tool that splits a model's internal signals into more readable, separate features for interpretation.
- Loop / layer tracing: examining the model's intermediate states after each repeated pass to see when information appears.
- The source gives only the abstract, so details of training, datasets beyond those named, and exact scores are not available here. · level: research-level
- Matched keywords: molecular, drug discovery, protein

<details><summary>Original abstract</summary>

RNA language models learn from unlabeled sequences to predict RNA structure, interactions, and function. However, how these different types of biological information emerge during computation remains unclear. Here, we introduce RiboLoop, a family of RNA foundation models that repeatedly apply shared Transformer layers, enabling greater computational depth without additional parameters while allowing representations traceable across successive loops. Across 31 non-coding RNA assays, RiboLoop models ranked first and second overall in zero-shot prediction of mutation effects on RNA activity. The top-ranked RiboLoop model outperformed Evo 2 (40B) using approximately 1/260 as many parameters while maintaining high inference throughput. With identical small predictors trained on each model's frozen representations, RiboLoop predicted secondary structure best on three of four standard test sets, and led in protein-binding prediction (22 data sets), non-coding RNA classification, and splicing-event prediction. Beyond performance, sparse autoencoder analyses identified features associated with RNA function, structure, and molecular interactions. Tracing representations across loops further revealed distinct computational trajectories: RNA function predictions approached final performance within the first few loops, whereas secondary structure predictions improved more gradually. Results establish that RiboLoop is parameter-efficient for RNA property prediction and for investigating how functional and structural information emerges through iterative computation, with potential in drug discovery and therapeutic design.

</details>

### [GPTFF-metal: A machine learning interatomic potential for metals and alloys validated across multiple properties](https://arxiv.org/abs/2612.12825)
*Jiangnan Zheng, Tenglong Lu, Fankai Xie et al.* · `cond-mat.mtrl-sci` · arXiv:2612.12825v1 · relevance 0.31

- **In one sentence**: GPTFF-metal is a metal-specific machine learning interatomic potential, trained on over 24 million metal and alloy structures from OMat24, that jointly predicts energies, forces and stresses and is checked against DFT and experimental references for several mechanical, thermal and defect properties.
- **In plain words**: Simulating how metals behave at the atomic level usually requires slow quantum calculations. This paper presents a faster, learned stand-in for those calculations, built specifically for metals and alloys. The authors trained it on a very large collection of simulated metal structures and report how accurately it predicts atomic forces and energies on a held-out validation set. They also compare its predictions for stiffness, vibration patterns, heat flow, melting points and vacancy movement against reference values for selected materials.
- **Why it matters**: Fast and accurate atomic-scale simulation of metals could help engineers and materials scientists screen alloys and study properties like strength and heat conduction without running costly calculations for each case. The text reports agreement with references only for selected systems, so its broader reliability across all metals is not established here.
- **Background needed**: - Interatomic potential: a mathematical function that gives the energy of a set of atoms and the forces pushing them, so atom movements can be simulated.
- DFT (density functional theory): a quantum-mechanical calculation method that is accurate but slow; machine learning potentials are trained to imitate it.
- OMat24: a large public dataset of computed structures for inorganic materials used for training.
- MeV (millielectronvolt): a small unit of energy; meV/Å is energy per distance, used for forces.
- MAE (mean absolute error): the average size of prediction errors; lower is better.
- Phonons, elastic constants, vacancies: vibrations of the atomic lattice, stiffness, and missing atoms in a crystal, respectively. · level: research-level
- Matched keywords: interatomic potential

<details><summary>Original abstract</summary>

Building on the original GPTFF, we updated its architecture to develop GPTFF-metal, a metal-specific machine learning interatomic potential trained on over 24 million metal and alloy structures from Open Materials 2024 (OMat24). With approximately 1.22 million trainable parameters, it jointly predicts energies, atomic forces, and stresses. On an official OMat24 validation subset comprising 397,129 configurations spanning 56 metallic elements, the force-prioritized model achieves a force mean absolute error (MAE) of 78.9 meV {\AA}^-1, while the model trained with equal energy and force weights achieves an energy MAE of 19.0 meV atom^-1. Predictions for selected systems generally agree with DFT or experimental references for elastic constants, phonon dispersions, lattice thermal conductivities, melting temperatures, and vacancy migration barriers. Trained on a large-scale dataset of metallic configurations, GPTFF-metal provides a domain-specific potential with accurate atomic-force predictions and high computational efficiency for simulating mechanical, thermal, and defect processes in metals and alloys.

</details>

## Biochemistry

### [Measuring Spatially Resolved Metabolic Enzyme Activity in Reproductive Tissues](https://www.biorxiv.org/content/10.64898/2026.12.06.771704v1)
*Carrow, E. L.; Slaughter, M.; Geyer, C. B. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.06.771704 v1 · relevance 0.08

- **In one sentence**: A low-cost histochemical protocol that stains unfixed reproductive tissue sections for oxidoreductase enzyme activity (nitroblue tetrazolium to formazan, co-labeled with fluorescence), demonstrated with lactate dehydrogenase in mouse seminiferous epithelium and succinate dehydrogenase as a test of adaptability.
- **In plain words**: Cells in reproductive tissues work differently depending on where they sit and what neighbors they have, but standard methods often grind the tissue up or only measure how much of a protein is present, not how active it is. This paper describes a simple staining method that shows where an enzyme is actively working inside intact tissue slices, using a color-forming chemical reaction. The authors used it on mouse testis to compare enzyme activity across different zones and stages of sperm development, and in mice lacking one version of a lactate enzyme.
- **Why it matters**: It offers a cheap, practical way to map enzyme activity in place, which the authors position as a complement to expensive spatial omics methods for generating hypotheses. The text does not report how the results compare with other methods or how broadly the approach has been validated, so its wider impact remains to be seen.
- **Background needed**: - Enzymes are proteins that speed up chemical reactions; oxidoreductases move electrons between molecules, which is how cells produce energy.
- Lactate dehydrogenase (LDH) and succinate dehydrogenase (SDH) are two such enzymes involved in cell energy metabolism.
- Histochemistry: staining thin tissue slices so that chemical activity appears as a visible color under a microscope.
- Nitroblue tetrazolium (NBT) is a dye that turns into an insoluble dark purple precipitate (formazan) when enzymes reduce it.
- Spatial omics: techniques that measure molecules while keeping track of their location in tissue.
- Seminiferous epithelium: the tissue lining the testis tubules where sperm are produced.
- Cryopreservation: rapid freezing to preserve tissue structure. · level: research-level

<details><summary>Original abstract</summary>

Reproductive tissues are metabolically heterogeneous, comprising distinct cell populations with physiological states that depend on their spatial organization and interactions with neighboring cells. Current methods for studying cellular metabolism often require tissue dissociation or rely on molecular abundance measurements rather than biochemical activity. Here, we describe a straightforward, low-cost, adaptable histochemical method for spatially resolving oxidoreductase enzyme activity in unfixed reproductive tissues. The method couples substrate-dependent reduction of nitroblue tetrazolium to insoluble formazan with fluorescent co-labeling of cellular or subcellular structures, enabling spatial segmentation and relative quantification of enzyme activity. We describe procedures for cryopreservation of delicate reproductive tissues, endpoint and time-series activity assays, and computational image analysis. Using lactate dehydrogenase (LDH) activity in the mouse seminiferous epithelium as a proof of concept, we demonstrate spatial differences in enzyme activity across spermatogenic compartments and epithelial stages, as well as genotype-associated differences in activity in mice lacking testis-specific lactate dehydrogenase C (LDHC). The method can be readily tailored to investigate alternative oxidoreductase reactions by choosing specific reaction substrates and cofactors. The method's adaptability is demonstrated using succinate dehydrogenase activity staining. This relatively low-cost and straightforward approach provides a practical complement to spatial omics technologies for generating and testing hypotheses concerning the functional metabolic organization of reproductive tissues.

</details>

### [Designed Binders for Therapeutic Modulation of Tau](https://www.biorxiv.org/content/10.64898/2026.12.05.771650v1)
*Liu, C.; Han, H. L.; Axell, E. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.05.771650 v1 · relevance 0.05

- **In one sentence**: Deep learning-designed compact binders that target the two hexapeptide aggregation motifs (VQIINK and VQIVYK) in tau's microtubule-binding repeat domain inhibit and reverse tau fibril formation in vitro and promote tau clearance when built into bioPROTACs in cells.
- **In plain words**: Tau is a protein that clumps into tangled fibers in Alzheimer's disease and related brain disorders. Because tau has no fixed shape, it has been hard to design drugs that grab it tightly and selectively. The authors used AI-based protein design to build small binders that attach to two short stretches of tau's sequence that drive clumping; the binders stopped new fibers from forming, broke up existing ones in test tube experiments, and helped remove tau inside cells.
- **Why it matters**: It offers a new way to target tau's aggregation core, a part of the protein that small molecules have struggled to reach, and it uses designed proteins rather than screening existing compounds. The text reports results only in vitro, in cell models, and one delivery test with mRNA, so whether this works in living animals or people is not shown here.
- **Background needed**: - Tau: a brain protein that, when it clumps into fibrils, is linked to Alzheimer's and other tauopathies.
- Intrinsically disordered protein: one that lacks a stable 3D shape, making it a hard drug target.
- Hexapeptide motif: a short six-amino-acid sequence that drives aggregation.
- Binder: a molecule that attaches tightly and selectively to a target.
- De novo protein design: creating new proteins with computer tools, including deep learning, rather than modifying natural ones.
- PROTAC / bioPROTAC: a construct that tags a protein for the cell's own disposal machinery; a bioPROTAC uses a protein-based binder.
- Affinity (nM): how tightly a binder holds its target; lower nanomolar numbers mean tighter binding.
- Substoichiometric: working at less binder than tau molecules.
- mRNA / lipid nanoparticle: a genetic message packaged in fatty droplets so cells make the binder themselves. · level: research-level

<details><summary>Original abstract</summary>

Tau aggregation, a hallmark of Alzheimer's disease and other tauopathies, is driven by two short hexapeptide motifs, VQIINK and VQIVYK, within the microtubule-binding repeat domain. The intrinsic disorder of tau has made high-affinity selective targeting exceptionally difficult. Using deep learning-based protein design, we created compact binders that engage these sequence motifs with affinities ranging from 4 to 65 nM. The designs bind both monomeric tau and mature fibrils, potently inhibit tau fibril formation at substoichiometric ratios and promote disassembly of preformed fibrils in vitro. In cell models, the designs block fibril formation, and when engineered into bioPROTACs, lead to substantial tau clearance. Lipid nanoparticle delivery of binder-encoding mRNA showed reduction of phosphorylated tau in solution. These results establish de novo design as a programmable strategy for targeting the tau aggregation core and provide a foundation for developing next-generation therapeutics across the spectrum of tauopathies.

</details>

## Pharmacology and drug discovery

### [Early assessment of the pro-arrhythmic risk of pre-clinical drugs](https://www.biorxiv.org/content/10.64898/2026.12.06.771753v1)
*Heitmann, S.; Atif, M.; Arjunan, S. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.06.771753 v1 · relevance 0.06

- **In one sentence**: A proposed early-stage cardiac safety screen that uses an "axis of arrhythmia" concept to estimate a drug's pro-arrhythmic risk from its effects on hERG and Cav1.2 channels measured at one test concentration.
- **In plain words**: Some drugs have been pulled from the market because they can disturb the heart's rhythm and cause potentially fatal irregular beats. Regulators currently ask drug makers to check whether a candidate blocks one key heart channel (hERG), but that test ignores other channels that help balance it out. This paper describes a multi-channel test meant for the earliest stages of drug development, which estimates risk using only one tested concentration of each drug.
- **Why it matters**: Early screening that catches heart-rhythm risk before costly clinical trials could save time and protect patients, and the approach aims to be more accurate than the single-channel test now required. The text does not show how well the method performs against real drugs or outcomes, so its practical value is not yet established.
- **Background needed**: - Ventricular action potential: the electrical pulse that makes the heart's lower chambers contract; its timing (repolarization) is controlled by ion currents flowing through channels.
- hERG channel: a potassium channel whose current (IKr) is critical for resetting the heart's electrical cycle; blocking it can prolong repolarization and trigger dangerous arrhythmias.
- Cav1.2: a calcium channel that carries inward current and partly offsets the effect of hERG block.
- Multi-channel assay: a lab test that measures several ion channels at once, rather than one.
- Axis of arrhythmia: a mathematical summary, from the paper's framing, that combines channel effects into a single direction indicating risk; details are not given in the text.
- Single test concentration: drug candidates are often tested at just one dose early on, so the method is designed to work with that limited data. · level: research-level

<details><summary>Original abstract</summary>

Cardiac safety is a major concern for drug developers and regulators. Approximately one quarter of drugs withdrawn from the market between 1990 and 2006 were due to potentially lethal proarrhythmic side-effects. All of those drugs were found to interfere with the repolarization phase of the ventricular action potential by blocking the delayed rectifier potassium current (IKr) which is carried by the human ether-a-go-go related gene (hERG) channel. As a result, international safety guidelines now require drugs to be screened for hERG block prior to conducting clinical trials. Yet the hERG test ignores the contributions of other ion currents that counterbalance IKr. Multi-channel assays thus promise more accurate predictions of proarrhythmic risk, provided they can be applied in a practical manner. In the early stages of development, drug candidates are usually only tested at a single concentration. The present study presents a multi-channel assay which can be used to triage safety screening during the earliest stages of development. It uses the mathematical concept of the axis of arrhythmia to predict the pro-arrhythmic risk of a drug directly from its effect on the hERG and Cav1.2 channels at a single test concentration.

</details>

### [Modulation of NOD2 Activation through Structural Modifications of Muramyl Dipeptide](https://www.biorxiv.org/content/10.64898/2026.12.07.771232v1)
*Ocius, K. L.; Wittle, L.; Chordia, M. D. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.07.771232 v1 · relevance 0.05

- **In one sentence**: A medicinal chemistry study that screens a diversity library for NOD2 activity, then builds a modular set of modified muramyl dipeptide (MDP) analogs that tune NOD2 agonism and NF-κB signaling, alone and with LPS.
- **In plain words**: The immune system uses a sensor called NOD2 to detect fragments of bacterial cell walls. A natural molecule that activates it, muramyl dipeptide (MDP), is a promising drug candidate but is cleared from the body too quickly to be practical. The authors screened about 25,000 compounds, found only weak hits, and so returned to chemically altering MDP itself to see which changes control how strongly it switches on the sensor.
- **Why it matters**: Controlling how strongly NOD2 is activated could matter for vaccine adjuvants, cancer immunotherapy, and the newly suggested role of NOD2 in the central nervous system, though the text does not establish any of these applications. The work is at the level of chemical design and cell-based signaling, so its clinical relevance is not yet shown.
- **Background needed**: - NOD2 is an innate immune sensor inside cells that recognizes peptidoglycan, a building block of bacterial cell walls.
- MDP is the smallest natural molecule known to activate NOD2; it is a sugar linked to a short peptide.
- NF-κB is a central switch that turns on inflammatory genes when immune sensors are triggered.
- LPS (lipopolysaccharide) is a bacterial surface molecule that also triggers immune responses; the paper examines NOD2 analogs alongside it.
- Chemical "masking" groups (such as lipophilic, fat-soluble tags and ProTide phosphate masks) are added to a drug to improve how it enters cells and survives in the body, then released.
- A high-throughput screen tests very large numbers of compounds quickly in automated assays. · level: research-level

<details><summary>Original abstract</summary>

Nucleotide-binding oligomerization domain-containing protein 2 (NOD2) is a central innate immune sensor of bacterial peptidoglycan, essential for maintaining intestinal homeostasis and shaping adaptive immunity. Alongside its established roles in vaccine adjuvancy and cancer immunotherapy, the detection of NOD2 agonists within the central nervous system has broadened the range of disorders in which NOD2 pharmacology may be relevant. However, the therapeutic use of muramyl dipeptide (MDP), the minimal natural NOD2 agonist, is constrained by unfavorable pharmacological properties and rapid systemic clearance. A high-throughput screen of a 25,260-compound diversity library against a NOD2 reporter line yielded 72 modestly active hits, none approaching the potency of MDP, which led us to return to structural modification of the MDP scaffold. We then developed a modular chemical library that integrates carbohydrate hydroxyl acylation, peptide esterification, cysteine-enabled dimerization, and ProTide-based phosphate masking to systematically tune NOD2 agonism. Lipophilic masking of MurNAc hydroxyl groups and structural modification of the iso-D-Glu residue modulated NOD2 agonist activity, with the resulting compounds exhibiting distinct effects on NF-{kappa}B signaling and immune responses, particularly during co-stimulation with LPS. Together, these analogs define a framework for tuning the potency and immune output of NOD2 agonists.

</details>

## Computational and systems biology

### [GRNBench: from raw counts to held-out evaluation of gene regulatory network inference in single-cell RNA-seq](https://www.biorxiv.org/content/10.64898/2026.12.07.771939v1)
*Bambini, G.; De Santis, L.; Mascaro, L. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.07.771939 v1 · relevance 0.18

- **In one sentence**: GRNBench is an open-source framework for reproducibly benchmarking gene regulatory network inference from single-cell RNA-seq, from raw counts through held-out evaluation against CollecTRI reference interactions.
- **In plain words**: Researchers try to work out which genes control which other genes by reading activity levels from individual cells. This paper presents a standard, open test setup for comparing the many software tools that do this, covering how the raw data is cleaned, what reference answers are used, and how results are scored. Across 159 public datasets, the authors report that agreement with the reference varied widely from dataset to dataset, and that simpler methods and a fixed cleaning routine did about as well as or better than more complicated choices.
- **Why it matters**: Comparisons of these network-inference methods often disagree because each study processes data and scores results differently, so a shared, reproducible benchmark could make future comparisons more reliable. The finding that adding a DNA-motif prior improved agreement for all three methods tested is a specific, checkable result, though the text does not show how well these conclusions transfer beyond the datasets and reference used.
- **Background needed**: - Gene regulatory network: a map of which genes switch other genes on or off.
- Single-cell RNA-seq: measures how active each gene is in thousands of individual cells; the raw data are counts of molecules per gene per cell.
- Preprocessing: cleaning steps applied before analysis, such as filtering low-quality cells or removing doublets (two cells captured together).
- Reference interactions (CollecTRI): a curated database of known gene-to-gene regulatory links, used as an answer key here, with some held out from choosing the pipeline.
- AUPRC and early precision: scores for how well a method ranks true links near the top of its predicted list.
- Mutual information, GENIE3, Pearson correlation: different ways of measuring whether two genes' activity levels are linked; GENIE3 is a tree-based method.
- Cis-regulatory motif prior: extra evidence from DNA sequence patterns indicating which genes a regulator can plausibly bind. · level: research-level

<details><summary>Original abstract</summary>

Benchmarks of gene regulatory network inference from single-cell RNA sequencing differ in how they process the data, use reference interactions and summarize accuracy. GRNBench is an open-source framework that makes these choices reproducible from raw counts to network evaluation. It builds preprocessing pipelines from an evidence-graded knowledge base, gives all methods the same inputs and scores them on reference interactions held out from pipeline selection. Across six preregistered experiments on 159 public datasets, agreement with CollecTRI varied widely across datasets. In a non-blind comparison, a fixed preprocessing pipeline outscored one selected by edge stability, including with added doublets or damaged cells. Among 28 methods run at default settings, mutual information outscored several tree-ensemble and regression methods. It also ran much faster than GENIE3 in separate timing measurements. Different methods typically shared few of their top-ranked edges. Adding a cis-regulatory motif prior increased agreement with CollecTRI for all three methods tested. For Pearson co-expression, the prior increased the AUPRC ratio in 117 of 119 datasets from distinct studies and improved mean early precision. Together, these findings support fixed preprocessing and simple expression-based methods as starting points and show why comparisons need to span multiple datasets.

</details>

### [LipidBoltz: fine-tuning a co-folding method for structure prediction of non-annular lipid-protein complexes](https://www.biorxiv.org/content/10.64898/2026.12.05.771604v1)
*Yang, L.-Y.; Luo, Y.; McShan, A. C.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.05.771604 v1 · relevance 0.13

- **In one sentence**: LipidBoltz fine-tunes the Boltz-1 co-folding model on 1,839 experimental non-annular lipid-protein complexes, adding protein-based rigid alignment and a diffusion loss weighted toward lipid coordinates and interface geometry, to predict lipid binding poses more accurately and plausibly than pretrained Boltz-1 and AlphaFold 3 on a 54-complex held-out benchmark.
- **In plain words**: Lipids are fatty molecules that often sit in specific pockets on proteins and help control immune responses, fat transport, and cell signaling. Existing general-purpose tools that predict how molecules fit onto proteins often get these lipid positions wrong or produce physically implausible shapes. The authors retrained an existing structure-prediction model on a curated set of known lipid-protein structures, and on a 54-case test set it placed lipids correctly more often than the models it was compared against.
- **Background needed**: - Protein structure prediction: software that predicts a protein's 3D shape from its sequence.
- Co-folding: predicting the shape of a protein and a bound molecule together.
- Non-annular lipid: a lipid bound at a specific pocket, not part of a surrounding membrane ring of lipids.
- Fine-tuning: further training an existing model on a smaller, specialised dataset.
- RMSD: a measure of how far predicted atom positions are from the experimental ones; lower is better (here 3 Å is the success cutoff).
- PoseBusters validity: checks that a predicted pose obeys basic chemical and physical rules.
- LDDT and TM-score: standard measures of how well a predicted protein shape matches the true one. · level: research-level

<details><summary>Original abstract</summary>

Lipids can bind to well-defined protein pockets to form non-annular lipid--protein complexes that regulate immune recognition, lipid transport, cell signaling, metabolism, and other biological processes. However, existing general- purpose docking and co-folding methods often struggle to accurately predict lipid binding poses while maintaining physical plausibility. To address this challenge, we introduce LipidBoltz, an open-source co-folding model that adapts Boltz-1 through fine-tuning on 1,839 curated experimental non-annular lipid--protein complexes, incorporating protein-based rigid alignment and an enhanced diffusion loss that emphasizes lipid coordinate accuracy and lipid--protein interfacial geometry. On a benchmark of 54 held-out lipid--protein complexes, LipidBoltz achieves higher mean lipid-pose success rates than pretrained Boltz-1 and AlphaFold 3 (60% versus 44% and 50% at a 3 [A] RMSD threshold, respectively). LipidBoltz also achieves higher mean PoseBusters-valid success rates at a 3 [A] RMSD threshold (54% versus 40% and 33%, respectively) while preserving high protein structure prediction accuracy (LDDT 0.91, TM-score 0.96). These improvements extend to lipid--protein complexes with low similarity to the training data, although generalization to structurally distant complexes remains challenging. By improving the accuracy and physical plausibility of predicted lipid binding poses, LipidBoltz provides a foundation for investigating lipid--protein binding modes at the atomic level and generating experimentally testable hypotheses in lipid biology.

</details>

## Neuroscience

### [Trajectory reorientation reflects the dynamics underlying motor-cognitive modulation in working memory](https://www.biorxiv.org/content/10.64898/2026.12.05.771615v1)
*Khanbeigi, A.-A.; Garg, S.; Litwinczuk, M. C. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.05.771615 v1 · relevance 0.10

- **In one sentence**: Combines trial-by-trial behaviour and fMRI in neurotypical adolescents and adolescents with neurofibromatosis type 1 to show that the sharpness of cortical activity's turn in state space after a button press shrinks under high working-memory load.
- **In plain words**: The study asks how a simple physical action, pressing a button, affects the next moment of a memory task, and whether the brain's activity pattern reflects this. Researchers recorded behaviour and brain scans (fMRI) in two groups of teenagers, one neurotypical and one with neurofibromatosis type 1, a genetic condition linked to neurodiverse profiles. After a press, both groups responded more slowly on the next trial, while changes in accuracy depended on memory load and group.
- **Why it matters**: It offers a geometric way to measure how movement and memory interact in the brain, which may help guide later mechanistic studies. The text does not show how far the measure generalises beyond these two groups, so its wider importance is still uncertain.
- **Background needed**: - Working memory: holding a small amount of information in mind for a short time.
- Memory load: how many items must be held; higher load is harder.
- fMRI (functional MRI): a scanner that tracks blood-flow changes as a proxy for brain activity.
- State space: a mathematical space where each axis is a measured quantity, so brain activity over time traces a path or trajectory.
- Trajectory reorientation angle: how sharply that path changes direction from one moment to the next.
- Neurofibromatosis type 1: a genetic condition that can affect brain development and attention.
- Trial-level analysis: examining each individual trial in sequence, rather than only averages. · level: research-level

<details><summary>Original abstract</summary>

Everyday behaviour often engages working memory and motor control together. In working memory tasks that require a motor response, it remains unclear how the preceding action relates to performance as memory load changes. We combine trial-level behavioural analysis with functional MRI in neurotypical adolescents and a neurodiverse cohort of adolescents with neurofibromatosis type 1. Following a button press, both groups respond more slowly on the next trial, whereas changes in accuracy vary with working memory load and participant group. We measure how sharply cortical activity changes direction in state space using the trajectory reorientation angle. Following a press, this angle decreases under higher load, with no detectable reduction under low load. Together, these findings suggest that cortical trajectory geometry is sensitive to the interplay between motor response history and working memory load. This geometric framework can guide mechanistic studies of how working memory and action interact in human cognition.

</details>

### [Shared behavioral effects conceal distinct neural signatures of MDMA and methylone](https://www.biorxiv.org/content/10.64898/2026.12.05.771433v1)
*Rosado, A. F.; George, A.; Aboharb, F. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.05.771433 v1 · relevance 0.09

- **In one sentence**: In male and female mice, MDMA and methylone produced similar enhancement of fear extinction recall and similar suppression of the serotonin-2A head-twitch response, yet whole-brain immediate-early gene and somatostatin-neuron mapping (with machine-learning analysis) separated them, most notably at hippocampal CA1.
- **In plain words**: Researchers compared MDMA (ecstasy) with methylone, a related drug, in mice. Both drugs helped mice lose a learned fear more effectively and both reduced a serotonin-linked head-twitching behavior, but their effects on brain activity differed. The clearest difference was in a memory-related region of the hippocampus, where MDMA increased activity and methylone decreased it.
- **Why it matters**: Both drugs are being studied as possible aids for PTSD therapy, so finding that similar behavioral effects hide different brain signatures may help guide the design of next-generation treatments. The link to human therapy is not established here; these are mouse experiments.
- **Background needed**: - MDMA and methylone are "entactogens," drugs that produce feelings of empathy and openness; both are structurally related.
- Fear extinction: a training procedure in which a learned fear response fades; drugs may make this easier to consolidate in therapy.
- Serotonin-2A head-twitch response: a rapid head movement in rodents used as a marker of serotonin-2A receptor activity, linked to psychedelic-like effects.
- Immediate-early genes (such as c-Fos): genes switched on in recently active neurons, used as a map of brain activity.
- Somatostatin (SST) interneurons: a type of inhibitory brain cell that dampens activity in nearby circuits.
- Machine learning / explainable AI: statistical tools that identify which brain regions most drive the group differences.
- Hippocampus CA1: a subregion important for contextual memory. · level: research-level

<details><summary>Original abstract</summary>

BACKGROUND: MDMA and methylone are structural analogs in the entactogen class of drugs. Although both compounds show efficacy in the treatment of posttraumatic stress disorder and in facilitating fear extinction, their pharmacological differences, and the necessity of co-administration with therapy are unknown. METHODS: We compared MDMA and methylone in serotonin-2A behavioral effects (head-twitch responses; n = 24) and fear extinction (n = 32) in male and female mice. In a separate cohort (n=48) we administered drug with or without extinction training followed by whole brain mapping of immediate-early gene and somatostatin neuron expression mapping across 315 brain regions. A machine learning platform and multivariate statistical model are used to define multiscale activation patterns that are shared by and distinguish the compounds. RESULTS: Entactogens enhanced fear extinction recall similarly, while suppressing serotonin-2A related head-twitch behavior. Brain regional activation patterns strongly distinguished MDMA, methylone, and vehicle; extinction affected the drug effect for MDMA but not methylone. While thalamic activation characterized the effect of both compounds, significant differences were observed in hippocampal, septal, and thalamic regions. Machine learning (explainable AI) approaches identified hippocampal CA1, a core region in contextual memory, as a significant discrepancy between MDMA (increased) and methylone (decreased). Somatostatin interneuron activation across cortex was suppressed by both drugs, but hippocampal somatostatin neuron suppression was stronger with MDMA then methylone. CONCLUSIONS: Structurally related entactogens MDMA and methylone share effects on learned fear suppression but have distinct brain activity patterns and effects on SST neuron populations. Machine-learning enhanced brain-wide cellular mapping revealed a hippocampal CA1 locus of distinction between these two drugs, which may inform the development of next-generation therapeutics for posttraumatic stress disorder.

</details>

## Genetics and genomics

### [Genome-wide Association Studies for Categorical Traits](https://www.biorxiv.org/content/10.64898/2026.12.06.771649v1)
*Teng, C.-S.; Chen, G.; Liu, C. et al.* · `genetics` · bioRxiv doi:10.64898/2026.12.06.771649 v1 · relevance 0.19

- **In one sentence**: This paper proposes an exact and several faster approximate GLMM-based GWAS association tests for nominal and ordinal categorical traits, controlling for relatedness via a genomic relationship matrix, and implements them in the R package CatGWAS.
- **In plain words**: Genome-wide association studies look for genetic variants linked to traits such as disease or crop characteristics. Most such methods handle measurements that are numbers or simple yes/no outcomes, but many traits come in unordered groups or ranked categories. This paper presents a way to test genetic variants against these categorical traits while accounting for family and population relatedness among the samples.
- **Why it matters**: Many real traits are categories rather than numbers, so a method that handles them directly could be useful in human, plant, and animal genetics. The authors report that their faster approximations give results similar to the exact test in simulations and were applied to rice and human data; the text does not establish broader performance beyond these tests.
- **Background needed**: - Genome-wide association study (GWAS): scans many genetic markers across the genome to see which ones go with a trait.
- Categorical trait: a trait sorted into groups. Nominal means unordered groups (e.g., colour types); ordinal means ranked groups (e.g., mild, moderate, severe).
- Binary trait: a special case with only two groups, which existing methods handle more readily.
- Relatedness control: samples that are related or from the same population can look alike for reasons other than the variant being tested; a genomic relationship matrix (GRM) is a table of how similar each pair of individuals is genetically, used to correct for this.
- Generalized linear mixed model (GLMM): a statistical model that handles non-normal outcomes and random effects such as relatedness.
- Pseudo response: a transformed stand-in for the outcome that lets the model be fitted more simply.
- Approximation: a faster calculation that avoids refitting the full model for every marker, at some cost in exactness. · level: research-level

<details><summary>Original abstract</summary>

Genome-wide association studies (GWAS) have primarily focused on continuous and binary traits, whereas many phenotypes of interest in human, plant, and animal studies are categorical in nature, including nominal clusters and ordinal scores. Accounting for sample relatedness through a genomic relationship matrix (GRM) is essential in GWAS settings, yet extending generalized linear mixed model (GLMM) association methods to categorical traits is computationally challenging. Existing methods are largely restricted to binary traits or a limited ordinal models. To our knowledge, no current GWAS methods provide GLMM support for nominal and ordinal traits while controlling genetic relatedness through a GRM. We present the first GWAS method for categorical traits with GLMM that accommodates both nominal and ordinal outcomes with polygenic background control. Using a pseudo response approach, we first develop an exact association test for nominal and ordinal traits and then propose several computationally efficient approximations that avoid repeatedly fitting the full model for each scanned marker. Simulation studies show that the approximate methods produce results similar to the exact method but require substantially reduced computational time. Applications to real rice and human data illustrate the practical utility of the proposed methods for categorical trait GWAS. The methods are implemented with an R package named CatGWAS, providing a practical and extensible tool for categorical trait association analysis in structured populations.

</details>

### [Wide-scale genetic structure, diversity, and connectivity of Asian black bears (Ursus thibetanus) across the range of the Japanese subspecies](https://www.biorxiv.org/content/10.64898/2026.12.05.766387v1)
*Koido, R.; Ohnishi, N.; Tsuda, Y.* · `genetics` · bioRxiv doi:10.64898/2026.12.05.766387 v1 · relevance 0.11

- **In one sentence**: Range-wide analysis of nuclear microsatellite and mitochondrial DNA markers in Japanese Asian black bears, identifying three mtDNA lineages, 16 nuclear genetic clusters, a major barrier across the Japanese Alps, sex-biased dispersal, and regional differences in diversity and effective population size.
- **In plain words**: This study looks at how the Japanese Asian black bear is divided into genetically distinct groups across its range. The researchers analyzed genetic markers from over 1,800 bears and found three broad maternal lineages and 16 nuclear clusters. They report that mountains, certain geological fault lines, and urban areas appear to limit movement between groups, and that bear populations differ in genetic diversity.
- **Why it matters**: The results give a genetic basis for judging which regional populations are most at risk and how management units might be drawn, which matters for conserving a forest mammal. The text does not report management decisions, so its practical impact is for the authors and wildlife managers to assess.
- **Background needed**: - Genetic structure: patterns showing which animal groups breed mostly among themselves.
- Microsatellites: short, repeated DNA segments used as nuclear genetic markers that are inherited from both parents.
- Mitochondrial DNA (mtDNA): DNA passed down through mothers, useful for tracing maternal lineages.
- Haplotype: a distinct mtDNA sequence type.
- Gene flow and connectivity: movement of genes between populations through animals moving and breeding.
- Effective population size (Ne): a measure of how many individuals effectively contribute genes to the next generation; small values signal higher risk of losing genetic variation.
- Philopatry and sex-biased dispersal: tendency of one sex (here, females) to stay near birthplace while the other (males) moves farther.
- Tectonic line: a geological fault zone, here one that runs through central Honshu. · level: intermediate

<details><summary>Original abstract</summary>

Wildlife species are integral to forest ecosystems, and characterizing their range-wide genetic variation is essential for preserving the evolutionary potential of both species and ecosystems. Here, we evaluated the population genetic structure and regional genetic status of the Japanese subspecies of the Asian black bear (Ursus thibetanus japonicus) across its distribution. We analyzed 16 nuclear microsatellite loci from 1,857 individuals and mitochondrial DNA (mtDNA) control region sequences from 1,052 individuals. The mtDNA analyses identified 63 haplotypes that formed three major lineages: eastern, western, and southern. Nuclear STRUCTURE analysis revealed 16 biologically meaningful genetic clusters. The main genetic gap occurred across the Japanese Alps, along the Itoigawa-Shizuoka tectonic line in central Honshu, as observed in other organisms, including oak species. Local genetic clusters and estimated effective migration surfaces identified reduced connectivity across several major basins and urbanized landscapes, suggesting that non-forest habitats restrict gene flow. Comparisons of spatial genetic structure across markers and sexes supported female philopatry and male-biased dispersal. Genetic diversity and effective population size (Ne) varied markedly among regions, with relatively high values in central Honshu and low values in several northern and western peripheral populations. Some populations with low diversity nevertheless contributed positively to between-population allelic diversity, highlighting their conservation significance. Together, these findings suggest that historical processes, landscape heterogeneity, and sex-biased dispersal have jointly shaped genetic variation in Japanese black bears, providing a genetic basis for evaluating regional conservation status and refining management units.

</details>

## Cell and molecular biology

### [The age-related decline of germline stem cells in C. elegans is regulated by Notch signaling](https://www.biorxiv.org/content/10.64898/2026.12.05.771601v1)
*Anderson, A. M.; Nugent, S.; Schedl, T. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.05.771601 v1 · relevance 0.22

- **In one sentence**: In aging C. elegans hermaphrodites, germline stem cells lose activity alongside reduced expression of the Notch target gene sygl-1 at protein, mature mRNA and nascent mRNA levels, and gain-of-function Notch pathway mutations extend stem cell function with age, suggesting the core Notch pathway acts cell-autonomously as a control point for this decline.
- **In plain words**: Stem cells that keep producing new cells tend to slow down as animals get older, and this paper asks why. Using tiny roundworms, the authors tracked a signaling switch called Notch and found that its output gene sygl-1 is systematically less active as the worms age. When they boosted Notch signaling in the stem cells, the cells stayed functional for longer.
- **Why it matters**: Loss of stem cell activity is a recognized feature of aging in mammals, so a clear genetic lever that slows it in a simple animal is worth noting. The text does not show whether the same mechanism operates in mammals, so any link to human aging remains an open question.
- **Background needed**: - Germline stem cells: cells in the reproductive organs of worms (and animals generally) that continually produce eggs or sperm.
- C. elegans: a microscopic roundworm widely used to study genes and aging because it is simple and short-lived.
- Notch signaling: a cell-to-cell communication pathway. A signal from a neighboring cell (a ligand) activates a receptor (here GLP-1), which switches on target genes that keep stem cells in a self-renewing state.
- Target genes lst-1 and sygl-1: genes switched on by Notch; their protein and RNA levels serve as readouts of pathway activity.
- mRNA: a short-lived copy of a gene used to make protein. Mature mRNA is the finished copy; nascent mRNA is newly made copy still being transcribed, indicating current gene activity.
- Gain-of-function mutation: a genetic change that makes a gene more active than normal.
- Cell autonomous: controlled from within the cell itself rather than by outside signals. · level: research-level

<details><summary>Original abstract</summary>

A decline in adult stem cell activity is a hallmark of mammalian aging. However, mechanisms that regulate the age-related loss of stem cells are poorly defined. We are leveraging the Caenorhabditis elegans germline stem cell system to understand how adult stem cell fate and activity changes during aging and discover interventions that can preserve stem cell function and promote healthy aging. We previously identified a rapid, age-related reduction in the number and activity of germline stem cells in mated hermaphrodites. Stem cells are maintained in a self-renewal fate through GLP-1/Notch signaling; the GLP-1 receptor promotes transcription of target genes in the stem cells, lst-1 and sygl-1. The extent of LST-1 and SYGL-1 protein expression in the germline is reduced during aging, suggesting that Notch pathway activity declines with age. Here, we documented developmental and age-related expression patterns of the Notch target gene, sygl-1, at the protein, mature mRNA, and nascent mRNA levels. We discovered systematic, age-related reductions in sygl-1 at all levels, suggesting the core Notch pathway is a control point for germline stem cell functional decline. We found that the Notch ligands, lag-2 and dos-3, and receptor, glp-1, were necessary to maintain germline stem cells in adult animals. Increasing Notch pathway activity in germline stem cells with gain-of-function mutations in lst-1, sygl-1, or glp-1 was sufficient to extend their functionality during aging, placing the core Notch pathway in a key regulatory role for germline stem cell aging. We analyzed the abundance of LAG-2 in the distal tip cell, a major source of Notch ligand, and found stable age-related expression levels. Our work supports a model that reduced Notch pathway activity in germline stem cells may be driven by control points downstream or parallel of Notch ligand expression, suggesting germline stem cell aging may be regulated cell autonomously in C. elegans.

</details>

### [Mapping Organelle Remodeling Dynamics during Viral Infections](https://www.biorxiv.org/content/10.64898/2026.12.06.771648v1)
*Lee, S.-C.; Pradeep, S.; Hirata Miyasaki, E. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.06.771648 v1 · relevance 0.18

- **In one sentence**: A live-cell imaging atlas of 17 tagged organelles in A549 lung cells during dengue and Zika infection, paired with a deep learning framework (DynaCell) that embeds, phenotypes, and temporally aligns organelle remodeling.
- **In plain words**: Viruses reshape the inner compartments of cells, but earlier studies mostly took snapshots at single time points, averaged across many cells, and looked at one compartment at a time. This paper builds a large set of live-cell movies tracking 17 compartments during dengue and Zika infection, and uses a computer model to measure how each compartment changes and in what order. The authors also report that the model can estimate infection and endoplasmic reticulum (a membrane network inside the cell) changes from ordinary phase-contrast images, and that it detected organelle changes during herpes simplex virus 1 infection without being retrained.</plain>
<parameter name="why">Ordering and coordinating changes across many organelles in single cells could help explain how viruses take over host cells, and the reusable dataset and tools may serve other perturbation studies. The text does not report how much these findings advance the field or whether they hold beyond the cell line and viruses tested.</plain>
<parameter name="background">- Organelles: compartments inside cells (for example the endoplasmic reticulum, mitochondria, Golgi), each with specialized jobs.
- Endogenous GFP-3xHA tag: a fluorescent glowing label added to a native gene so its protein can be seen in living cells.
- A549: a common human lung cell line used in laboratory research.
- Dengue (DENV), Zika (ZIKV), herpes simplex virus 1 (HSV-1): viruses that infect human cells and rearrange their internal structures.
- Quantitative phase imaging: a label-free microscopy method that measures how light bends through cells, revealing structure without dyes.
- Deep learning embedding: a method that converts images into numerical summaries so that similar cell states can be compared by computer.
- Trajectory alignment: lining up changes over time across cells so that the sequence of events can be compared.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Cells remodel their organelles as they change state, but most studies measure this at fixed endpoints, in population averages, and one organelle at a time. This leaves the order, coordination, and heterogeneity unclear. We report the Infectomics Imaging Atlas: 23 A549 lines with endogenous GFP-3xHA tags across 17 organelles (Organelle Box), imaged live during dengue (DENV) and Zika (ZIKV) infection with an infection sensor and quantitative phase imaging (Infectomics Imaging Dataset). We analyze the cell and organelle morphodynamics with a deep learning framework (DynaCell) for embedding, phenotyping, and alignment of remodeling. Ranking markers by phenotypic shift identified virus-specific remodeling across organelles. We align remodeling trajectories to the infection sensor, resolving order of organelle remodeling. DynaCell enables measurement of infection and ER remodeling from the phase channel alone using fluorescent reporters for supervision. In a test of generalization, DynaCell detected the degree of organelle remodeling during herpes simplex virus 1 (HSV-1) infection without retraining. These tools form a reusable resource for modeling how perturbations rewire cellular organization.

</details>

## Immunology and microbiology

### [Retron-mediated reversal of mcr-1 restores colistin susceptibility in Escherichia coli](https://www.biorxiv.org/content/10.64898/2026.12.09.770726v1)
*Kaur, D.; MacLean, C.* · `microbiology` · bioRxiv doi:10.64898/2026.12.09.770726 v1 · relevance 0.17

- **In one sentence**: A retron-based recombineering system (a bacterial-derived DNA-editing tool) is used to rewrite the mcr-1 colistin resistance gene in E. coli, both on the chromosome and on plasmids, and is shown to be transferable between cells on a mobilizable plasmid.
- **In plain words**: Some bacteria resist colistin, a last-resort antibiotic, because they carry a gene called mcr-1, which can also spread between bacteria on small loops of DNA called plasmids. This paper asks whether the resistance gene can be edited directly so the bacteria become susceptible again, instead of killing them off. The authors report that their editing system reduced the share of colistin-resistant cells in mcr-1-carrying populations, with editing efficiencies approaching 99% within 24 hours, and that the editing machinery could itself be passed to other bacteria.
- **Why it matters**: Most approaches to antibiotic resistance try to kill resistant bacteria, whereas this work tries to rewrite the resistance gene so that surviving cells lose it, which could matter as colistin resistance spreads. The text is a short abstract, so it does not show how well this works outside lab conditions, in other species, or in real-world settings; its practical relevance remains to be tested.
- **Background needed**: - Antimicrobial resistance: bacteria evolving to survive antibiotics that once cleared them.
- Colistin: an older antibiotic used as a last-resort drug for severe infections caused by multi-drug-resistant Gram-negative bacteria such as E. coli.
- mcr-1: a gene that makes bacteria resistant to colistin; it can sit on mobile plasmids and spread between bacteria.
- Plasmid: a small, separate loop of DNA in bacteria that can be copied and passed to other cells.
- Recombineering: a lab technique that uses enzymes to swap or rewrite specific DNA sequences inside cells.
- Retron: a bacterial system that produces short DNA molecules and can be repurposed to deliver edits to DNA.
- Mobilizable plasmid: a plasmid that can be transferred from one bacterium to another. · level: research-level

<details><summary>Original abstract</summary>

Antimicrobial resistance (AMR) is a growing threat to global health, creating an urgent need for approaches that can directly reverse bacterial resistance. Here, we demonstrate that retron-mediated recombineering can directly rewrite resistance determinants within bacterial populations, providing an alternative to strategies that rely on the elimination of resistant bacteria. Unlike bactericidal genome-editing approaches, retron-mediated editing enables the progressive conversion of resistant populations through targeted genetic modification. Using the mobile colistin resistance gene (mcr-1) as a model target, we engineered a retron-based editing system capable of introducing targeted mutations into both chromosomal and plasmid-encoded copies of mcr-1 in Escherichia coli. Retron-mediated editing rapidly reduced the frequency of colistin- resistant cells in populations carrying mcr-1, with editing efficiencies approaching 99% within 24 hours. We further demonstrate the horizontal transfer of an mcr-1-targeting retron editing system using a mobilizable plasmid, providing proof-of-principle for the dissemination of resistance-targeting editing machinery between bacterial populations. Collectively, these findings establish retron-mediated recombineering as a programmable approach for rewriting antimicrobial resistance determinants.

</details>

### [Retron ADP-ribosyltransferases target translation release factors to defend against phages](https://www.biorxiv.org/content/10.64898/2026.12.06.771716v1)
*Corona, F.; Moggridge, S.; Spatharas, P. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.06.771716 v1 · relevance 0.14

- **In one sentence**: Retron toxins (RcaTs) from bacterial anti-phage defense systems ADP-ribosylate a conserved histidine next to the GGQ catalytic motif of release factors RF1 and RF2, arresting translation at stop codons and triggering ribosome collisions, with phage release-factor homologues lacking that histidine able to bypass the defense.
- **In plain words**: Bacteria defend themselves against viruses that infect them (phages) using many tools, and this paper looks at one: a toxin from a bacterial "retron" defense system. The toxin attaches a small chemical tag (an ADP-ribose group) to a specific spot on two proteins that tell the cell's protein-making machinery where to stop building a protein. Because those proteins can no longer do their job, the ribosome stalls at the stop signal and the cell effectively shuts down protein production. Some phages carry versions of these proteins that lack the tagged spot, and two of these were shown to get around the defense.
- **Why it matters**: It describes a bacterial defense that uses chemical tagging of proteins, a mechanism previously reported only for nucleic acid targets, and it links that to a phage counter-strategy. The text supports these findings for the systems studied; wider significance for other defenses or for human biology is not established here.
- **Background needed**: - Phages are viruses that infect bacteria; retrons are bacterial defense systems that trigger cell-level defenses when a phage is detected.
- ADP-ribosylation is the addition of a chemical tag to a protein, which can change its activity; it is known in mammals for targeting viral proteins.
- Ribosomes build proteins from messenger RNA; release factors (RF1, RF2) recognize stop codons and release the finished protein.
- The GGQ motif is a short sequence in release factors needed for their release activity.
- Ribosome collisions occur when stalled ribosomes pile up on the same messenger RNA; ribosome profiling and cryo-electron tomography are methods for mapping and imaging ribosomes. · level: research-level

<details><summary>Original abstract</summary>

Post-translational modifications play a key role in host-pathogen interactions. Although numerous mammalian ADP-ribosyltransferases are known to target viral proteins during infection, ADP-ribosylation as a bacterial defense mechanism against phages has only been reported for nucleic acid targets. Here, we show that the toxic effectors of the largest family of retron bacterial defense systems, Retron cold-anaerobic toxins (RcaTs), specifically ADP-ribosylate host release factors RF1 and RF2, leading to translation arrest. ADP-ribosylation occurs at a conserved histidine, immediately adjacent to their conserved catalytic GGQ motif required for peptidyl-tRNA hydrolysis. Using Retron-Sen2 as a model, we demonstrate that RcaT is recruited to the ribosome by the ribosomal protein L7/L12, which facilitates access to release factors. Release factor ADP-ribosylation prevents nascent-polypeptide release, arresting translation at the termination codon, and triggers extensive ribosome collisions, as revealed by ribosome profiling and cryo-electron tomography. This specific histidine ADP-ribosylation of release factors also occurs by toxic RcaT retrons during phage infection and is essential for antiviral defense. At the same time, phages encode a plethora of release factors that lack the targeted histidine. We show that two such homologues can bypass RcaT toxicity and thereby circumvent retron-mediated immunity. Together, these findings establish release factor-specific ADP-ribosylation as a strategy to disable ribosome translation termination during host-pathogen interactions.

</details>

## Cancer biology

### [Chromosome mis-segregation biases revealed by Micronucleus and same-cell Main nucleus genome analysis (MnM-Seq)](https://www.biorxiv.org/content/10.64898/2026.12.06.771715v1)
*Xu, R.; Kukalev, A.; Bruckner, L. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.06.771715 v1 · relevance 0.08

- **In one sentence**: MnM-seq is a laser-microdissection method that sequences the DNA of a micronucleus and the main nucleus from the same single cell, benchmarked with CRISPR-induced fragments, spindle and microtubule drugs, extrachromosomal DNA, and primary liposarcoma samples.
- **In plain words**: Cells sometimes pack chromosome pieces that were left behind during cell division into small extra bubbles called micronuclei, and these pieces can later be scrambled and contribute to cancer. This paper describes a way to read the DNA inside one of these bubbles and, in the same cell, the DNA in the main nucleus, so the two can be compared. The authors tested it on engineered cells and cancer cells, and on tumour samples from patients with liposarcoma, where it detected MDM2 gene amplifications inside micronuclei.
- **Why it matters**: Micronuclei are linked to how tumours evolve and change their genomes, so a method that shows which chromosome pieces end up in them, and where, could help study chromosomal instability in patient samples. The text reports that the method captured known biases in which chromosomes get packed into micronuclei, but its clinical value is still only suggested by the authors ("has the potential"), not shown.
- **Background needed**: - Chromosomes: the DNA of a cell, normally held in the main nucleus, split into pieces.
- Mis-segregation: errors when a dividing cell shares out its chromosomes unevenly.
- Micronucleus: a small separate compartment outside the main nucleus that holds lost chromosome material.
- Chromosomal instability: a tendency for chromosomes to keep changing, common in cancer.
- Laser microdissection: using a focused laser to cut out a single tiny structure under a microscope for DNA sequencing.
- Sequencing and haplotype: reading DNA letter by letter; a haplotype is the version of a chromosome inherited from one parent.
- CRISPR-Cas9: a gene-editing tool used here to cut chromosomes on purpose.
- MDM2 amplification: extra copies of a cancer-related gene, a hallmark of liposarcoma.
- Extrachromosomal DNA (ecDNA): circular DNA pieces floating outside the normal chromosomes. · level: research-level

<details><summary>Original abstract</summary>

Mis-segregated chromosomes are frequently encapsulated into micronuclei, spatially distinct extranuclear structures adjacent to the primary (main) nucleus. Micronuclei contribute to tumour evolution through the generation of simple and complex rearrangements, highlighting the need for methods to systematically profile the identity of the micronuclear genomic content. Here, we present micronucleus and main nucleus sequencing (MnM-seq), a laser-microdissection-based method for parallel genomic profiling of the micronuclear and its corresponding primary nuclear content of the same single cell. We benchmarked MnM-seq on micronuclei containing CRISPR-Cas9 cleavage-induced acentric chromosome fragments. MnM-seq accurately resolved the CRISPR-Cas9 mediated breakpoint and targeted haplotype. MnM-seq also captured known chromosome biases of micronucleation induced by pharmacological perturbation of microtubule polymerisation or spindle assembly checkpoint. While both drug classes mainly generated whole chromosome mis-segregation, microtubule depolymerisation induced micronuclei with an increased number of fragments. Moreover, MnM-seq was able to detect micronucleated extrachromosomal DNA (ecDNA) in cancer cells. Finally, MnM-seq was applied to primary liposarcomas and detected pathognomonic MDM2 amplifications in micronuclei. Thus, MnM-seq enables accurate assessment and analysis of paired micronuclear and nuclear genomic content, combined with spatial information in patient samples, which has the potential to uncover clinically relevant insights about chromosomal instability in cancer.

</details>

### [Progesterone receptor reprograms estrogen signaling in endometrial cancer through altered genomic binding](https://www.biorxiv.org/content/10.64898/2026.12.04.771445v1)
*Rush, C. M.; Mackamul, R.; Kitchen, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.04.771445 v1 · relevance 0.05

- **In one sentence**: In endometrial cancer cell lines with inducible progesterone receptor (PR), progesterone blunts estrogen-driven gene activation by redistributing estrogen receptor alpha (ER) binding across the genome, in contrast to the cooperative PR-ER behavior reported in breast cancer cells.
- **In plain words**: Hormones like estrogen can fuel some uterine (endometrial) cancers, and progesterone is used to counter that effect, but how the two hormone receptors interact is not well understood. The authors gave cultured endometrial and breast cancer cells a way to switch on the progesterone receptor, then compared which DNA sites the estrogen receptor sits on with and without progesterone. In endometrial cells, progesterone reduced growth and weakened estrogen-driven gene switching, while in breast cancer cells progesterone instead increased growth and the two receptors worked more together.
- **Why it matters**: It offers a molecular explanation for why progesterone opposes estrogen in endometrial cancer but not in breast cancer, which may matter for hormone-based treatment choices. The text reports cell-line findings only, so how far this applies to patients is unclear.
- **Background needed**: - Estrogen receptor alpha (ER) and progesterone receptor (PR) are proteins inside cells that switch genes on or off when bound by their hormone.
- Once activated, these receptors attach to specific stretches of DNA ("binding sites") to control nearby genes; "chromatin occupancy" means where they sit on the DNA.
- Endometrial cancer is a cancer of the uterine lining where estrogen promotes growth and progesterone is often used to counter it.
- Ishikawa, HCI-EC-23 and T-47D are cell lines (cells grown in dishes) used as models of endometrial and breast cancer.
- "Inducible" expression means the receptor is turned on by a drug or signal, so researchers can control its presence.
- Results come from laboratory cells, not patients or animals. · level: research-level

<details><summary>Original abstract</summary>

Progesterone is effective at opposing estrogen-driven growth in endometrial cancer (EC); however, the molecular basis of progesterone receptor (PR) and estrogen receptor alpha (ER) antagonism remains poorly understood. In breast cancer, where progesterone and estrogen can act cooperatively, ER and PR work together through shared genomic binding sites. To determine how PR and ER influence each other's actions in EC, we established Ishikawa and HCI-EC-23 cells with inducible PR expression. Treatment with progesterone reduced growth specifically in PR-expressing cells. The addition of progesterone to PR-expressing models attenuated estrogen-induced gene expression, while much of the progesterone-associated expression pattern remained unaffected by combined treatment. ER chromatin occupancy was altered at thousands of sites in the combination treatment compared to estrogen alone, with the majority of gained ER sites also occupied by PR. Reduced ER bound sites were found near estrogen-induced genes that lost their induction in the combination treatment, while gained ER sites were found near progesterone-induced genes that maintained expression in the combination treatment. In contrast to EC cells, T-47D breast cancer cells exhibited increased growth with progesterone treatment. T-47D cells showed similar relocalization of ER upon combination treatment, although there was more binding and transcriptional response overlap between estrogen-only and progesterone-only treated samples. PR bound sites differed substantially between cell-types, consistent with the opposite effects on growth. Overall, we found that similar molecular mechanisms underlie ER and PR joint activity in breast and EC cells, but with phenotypic and transcriptional cooperativity observed in breast cancer and antagonism found in EC.

</details>

## Ecology and evolution

### [Genomic insights into population structure and migratory connectivity in a Palearctic passerine,Blyth's reed warbler (Acrocephalus dumetorum)](https://www.biorxiv.org/content/10.64898/2026.12.05.771630v1)
*Ishtiaq, F.; Daroch, N.; Hansson, B. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.05.771630 v1 · relevance 0.10

- **In one sentence**: A genotyping-by-sequencing study using 308 neutral genome-wide SNPs finds weak but significant genetic differentiation among Blyth's reed warbler breeding populations (Finland, Kazakhstan) and Indian stopover and wintering samples, with most Indian birds genetically distinct from the sampled breeding populations.</one_liner>
<parameter name="plain">This paper studies a small migratory songbird, Blyth's reed warbler, which breeds in northern Eurasia and spends the winter mostly in India. The researchers used DNA markers to compare birds from two breeding areas (Finland and Kazakhstan) with birds caught in India during migration and winter. They found that most Indian birds have genetic profiles that don't match the two sampled breeding groups, suggesting they come from breeding populations that were not sampled.
- **Why it matters**: The text suggests that birds from a wide breeding range may gather in a much smaller wintering area, so harm at those wintering sites could affect the whole species. This is a plausible concern but the study's own data are limited, so it is a hypothesis informed by these markers rather than a demonstrated population effect.
- **Background needed**: - Migratory connectivity: which breeding areas link to which wintering areas for a migrating species.
- Single nucleotide polymorphisms (SNPs): single-letter DNA variations used as genetic markers to tell populations apart.
- Genotyping-by-sequencing (GBS): a low-cost method that reads DNA at many selected sites across the genome.
- Genetic differentiation: how much the genetic makeup of populations differs; here it is described as low but statistically significant.
- Neutral SNPs: markers assumed not to be under natural selection, so they reflect population history and movement rather than adaptation.
- Palearctic and Indo-European flyway: the Eurasian breeding region and the migration route linking Europe/Asia with South Asia. · level: intermediate

<details><summary>Original abstract</summary>

The Blyth's reed warbler (BRW; Acrocephalus dumetorum) is a long-distance Palearctic migrant whose global population almost entirely winters in the Indian subcontinent. In migrating species, understanding population structure, genetic variation, and migratory connectivity between breeding and non-breeding areas is vital to predict population dynamics under global change. We used a genotyping-by-sequencing (GBS) approach to identify single nucleotide polymorphisms (SNPs) to explore the genetic structure and migratory connectivity between two breeding populations (Finland and Kazakhstan) and samples from stopover and wintering sites (India) of the BRW. A total of 308 unlinked, putatively neutral, genome-wide SNPs were identified. Our study found low, but significant, levels of genetic differentiation among the sampled BRW populations and a clear population structure. We show that the majority of BRW individuals sampled from North and South India display genetic profiles that are different from populations in Finland and Kazakhstan. This pattern suggests that some individuals from the Finland/Kazakhstan populations overwinter at these sites, whereas most of the birds may originate from unsampled breeding populations of this widely distributed species. The novel SNP markers provide a first insight into the population ecology and inform the conservation needs of an understudied species using the Indo-European flyway. Specifically, our data align with previous predictions that birds from across a broad breeding range converge in a substantially smaller wintering region. Thus, adverse changes at wintering sites may have a disproportionate impact on the whole species.

</details>

### [Modelling reveals the potential of gene drives for dengue control](https://www.biorxiv.org/content/10.64898/2026.12.05.771568v1)
*Han, Y.; Champer, J.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.05.771568 v1 · relevance 0.09

- **In one sentence**: An individual-based simulation of Aedes mosquito populations and human dengue transmission that compares suppression and modification homing gene drives, including the effects of drive failure and resistance.
- **In plain words**: Dengue is a viral disease spread mainly by Aedes mosquitoes, and there is no specific antiviral drug for it. This paper uses a computer model of mosquitoes and people to test whether "gene drives," which are genetic tools that push a trait through a mosquito population faster than normal inheritance, could reduce dengue. The authors report that these drives cut transmission under favorable settings, but that protection could be followed by a rebound in infections if the drive stops working.
- **Why it matters**: Gene drives have been discussed as a possibly cheaper alternative to repeated mosquito releases, so a model that includes human infection as well as mosquito numbers speaks to a real public health question. The text is only an abstract, so the strength of the conclusions depends on model assumptions that are not described here.
- **Background needed**: - Dengue: a viral illness spread by Aedes mosquito bites; no specific antiviral treatment is available.
- Gene drive: a genetic system that spreads a chosen gene through a population more often than standard inheritance would.
- Suppression drive: aims to reduce the mosquito population itself.
- Modification drive: aims to change mosquitoes so they transmit less virus, without necessarily reducing their numbers.
- Homing: the drive copies itself onto the matching chromosome in offspring.
- Resistance: mosquitoes evolve versions of the target DNA that the drive can no longer copy, which can stop the drive.
- Individual-based model: a simulation that tracks each mosquito and person rather than averages.
- Sterile Insect Technique: releasing sterilized males to reduce wild populations; needs repeated large releases. · level: intermediate

<details><summary>Original abstract</summary>

Dengue fever, primarily transmitted by Aedes mosquitoes, is a global health threat. No specific antiviral treatments are available, and the number of regions at risk is increasing. Genetic control strategies such as the Sterile Insect Technique have shown effectiveness in mosquito population management but require sustained and large-scale releases, necessitating investment of substantial labor and economic resources. Gene drives represent a promising alternative with possibly greater efficiency and lower resource requirements. However, their potential effects on Aedes population dynamics and dengue transmission remain poorly understood. Here, we developed an Aedes-specific individual-based model incorporating human populations and dengue transmission to evaluate different gene drive systems. Both suppression and modification homing drives substantially reduced dengue transmission under favorable parameters and provided considerable protection even with reduced performance and increased vulnerability to resistance. However, temporary protection was followed by a rebound in dengue infections after drive failure, potentially exceeding baseline transmission. These findings highlight the potential of gene drives for dengue control while emphasizing the need for detailed evaluation of their long-term epidemiological consequences.

</details>

## Plant biology

### [Engineering conditional interference of gibberellin signalling to enhance warm-submergence tolerance in plants](https://www.biorxiv.org/content/10.64898/2026.12.03.771177v1)
*He, Y.; Sun, Y.; Chirinos, X. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.03.771177 v1 · relevance 0.06

- **In one sentence**: In Arabidopsis, warm submergence worsens flooding injury and promotes growth-hormone-driven elongation, and a synthetic gibberellin-repression circuit (SynGAI) that responds to both temperature and oxygen improved survival and starch retention, with a proof-of-concept extension to Camelina sativa.
- **In plain words**: Plants that are flooded can drown because they lack oxygen, and this paper asks how the temperature of the water changes that risk. The authors found that warm floodwater made Arabidopsis plants more injured, partly because the plants kept growing taller, which used up their energy reserves. They built a genetic switch that holds back growth only when the plant is both warm and submerged, and this helped the plants survive flooding while growing normally otherwise; they also tested the idea in the oilseed crop Camelina.
- **Why it matters**: Flooding is a growing agricultural concern, and the paper links a practical problem to a specific trade-off between growth and survival that engineers could target. The text reports only lab-plant results with one crop tested briefly, so whether the approach works in field conditions is not shown here.
- **Background needed**: - Submergence: when water covers a plant, oxygen cannot reach its roots and submerged tissues, which stresses or kills it.
- Hypoxia: low-oxygen conditions inside plant tissue.
- Gibberellin (GA): a plant hormone that promotes stem and petiole (leaf stalk) elongation; GAI is a protein that represses GA signalling.
- Starch: the plant's stored sugar reserve, which helps it survive stress.
- Synthetic genetic circuit: engineered genes arranged to act like an on/off switch that responds to chosen signals, here temperature and oxygen.
- Arabidopsis thaliana: a small model plant widely used in lab research; Camelina sativa is an oilseed crop. · level: research-level

<details><summary>Original abstract</summary>

Flooding threatens plant survival, yet how temperature influences submergence tolerance remains poorly understood. Here, we identify temperature-dependent growth regulation as a potential determinant of flooding tolerance. In Arabidopsis thaliana, low temperature markedly improved survival, whereas elevated temperature intensified injury despite broadly conserved hypoxia-responsive transcription. Warm submergence enhanced growth-promoting hormone responses and stimulated growth, whereas constitutive repression of GA signalling improved survival, suggesting a trade-off between growth and flooding tolerance. To overcome this trade-off, we engineered SynGAI (Synthetic GAI system), a multilayer synthetic genetic circuit integrating temperature and oxygen signals to preferentially restrict growth during warm submergence. SynGAI restricted petiole elongation and promoted starch retention during warm submergence, improving flooding tolerance in Arabidopsis while maintaining normal growth under favourable conditions. Its application in the oilseed crop Camelina sativa further demonstrated the potential to extend this synthetic biology approach beyond model plants. Together, our findings highlight the potential of synthetic biology to integrate multiple environmental signals into adaptive plant responses, providing a versatile strategy for engineering crop resilience.

</details>

### [Evolutionary analysis of zinc acquisition identifies MpZIP1 and MpZIP2 as zinc transporters in Marchantia polymorpha](https://www.biorxiv.org/content/10.64898/2026.12.04.771424v1)
*Voccia, M.; Lefebvre-Legendre, L.; Rico-Resendiz, F. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.04.771424 v1 · relevance 0.06

- **In one sentence**: This paper uses evolutionary comparison of ZIP metal transporters to identify MpZIP1 and MpZIP2 as candidate zinc uptake proteins in the liverwort Marchantia polymorpha.
- **In plain words**: Plants need zinc, a trace mineral, but we know much less about how the earliest land plant groups, such as liverworts, pull it in from soil than we do about flowering plants. The researchers looked at a family of metal-carrying proteins called ZIPs in the liverwort Marchantia polymorpha. They report that two of them, MpZIP1 and MpZIP2, are the strongest candidates for taking up zinc.
- **Why it matters**: Understanding how early land plants got their minerals helps explain the evolutionary steps that allowed plants to colonize land. The text only describes these two proteins as "prime candidates," so the work points toward a likely mechanism rather than establishing it, and the abstract excerpt gives no detail on the experiments used to test them.
- **Background needed**: - Zinc is an essential trace nutrient: plants need small amounts to grow, and too little or too much harms them.
- ZIP transporters are membrane proteins that move zinc (and related metals) into cells.
- Liverworts are small, mat-forming non-flowering plants, among the earliest-diverging lineages of land plants.
- Evolutionary analysis compares gene families across species to infer which members likely do which job.
- "Candidate" means a protein suspected of a role that still needs confirmation. · level: intermediate

<details><summary>Original abstract</summary>

Zinc is an essential micronutrient for plant growth and development. While zinc uptake in angiosperms and green algae has been well characterized, the mechanisms underlying zinc acquisition in earliest-diverging land plant lineages, particularly liverworts, remain largely unknown. Characterizing metal transporters in these lineages is crucial to understanding the mineral nutrition in early land plants and the key evolutionary innovations that contributed to terrestrialization. Here, we investigated the ZIP family of metal transporters in Marchantia polymorpha and identified MpZIP1 and MpZIP2 as prime candidates for zinc acquisition.

</details>

## Bioengineering and synthetic biology

### [Modular Engineering of Saccharomyces boulardii toward Programmable Immunotherapy](https://www.biorxiv.org/content/10.64898/2026.12.05.771087v1)
*Son, J.; Wang, J.; Wang, W. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.05.771087 v1 · relevance 0.08

- **In one sentence**: The paper builds a modular set of recognition, effector, and reporter parts into the probiotic yeast Saccharomyces boulardii to display tumor-targeting antibody fragments, secrete cytokines, and track the yeast by bioluminescence in the gut.
- **In plain words**: Researchers worked with a harmless probiotic yeast that is taken by mouth and tried to turn it into a programmable living drug for the gut. They gave it three separable add-on parts: one to recognize cancer-linked targets, one to make and release immune-signaling proteins, and one that glows so the yeast can be detected. The text reports that the yeast displayed antibody fragments on its surface, released three cytokines that could slow colon tumor growth, and produced a detectable light signal recovered from gut samples after oral dosing.
- **Why it matters**: Oral living therapies that can be reprogrammed and tracked could offer a way to deliver immune-active molecules directly in the gut, which is of interest for cancer and other gut conditions. The text is a laboratory and animal-stage report, so its clinical relevance is not yet shown.
- **Background needed**: - Probiotic yeast: a live yeast that is considered safe to eat and is used as a supplement.
- Chassis: the host organism into which engineered genetic parts are installed, like a base platform.
- Antibody fragments (scFv, VHH): small pieces of antibodies that bind specific targets; here they are displayed on the yeast's outer surface.
- Tumor-associated antigens: molecules found on or near cancer cells that the immune system or drugs can target.
- CD3 and T cell signaling: CD3 is part of the T cell's activation machinery; a surface-displayed CD3 binder can trigger that signaling.
- Cytokines: signaling proteins that tell immune cells how to respond.
- Secretion signal peptide: a short tag that directs a protein out of the cell.
- NanoLuc reporter: a small luciferase enzyme that produces light, used to measure or locate cells.
- Modular: parts that can be swapped or combined independently. · level: research-level

<details><summary>Original abstract</summary>

The probiotic yeast Saccharomyces boulardii is a promising living therapeutic chassis organism owing to its established safety in humans and capacity for mammalian protein expression. Its potential application in gut immunotherapy motivates the development of programmable antigen recognition, delivery of immunomodulatory proteins, and in vivo monitoring. Here, we established a modular engineering framework for S. boulardii comprising three independently implemented functional modules: recognition, effector, and reporter. The recognition module enabled functional surface display of single-chain variable fragments (scFvs) and single-domain antibodies (VHHs) targeting multiple tumor-associated antigens and supported T cell signaling through surface-displayed CD3 scFv. The effector module, after secretory signal peptide engineering, afforded efficient extracellular production of multiple heterologous proteins, including three bioactive cytokines that could suppress colon tumor growth. Finally, intracellular and secretion-associated NanoLuc reporter systems enabled noninvasive detection of yeast-associated bioluminescence and recovery of reporter activity in gastrointestinal samples following oral administration. Collectively, these findings expand the functional programmability of S. boulardii and establish a foundation for developing modular yeast-based gut immunotherapies.

</details>

### [Peptide Nucleic Acid-Based Biomolecular Condensates Enable Enzyme-Resistant Cargo Retention](https://www.biorxiv.org/content/10.64898/2026.12.06.770542v1)
*Beauchemin, L. W.; Sarabia-Castillo, D.; Loas, A. I. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.06.770542 v1 · relevance 0.05

- **In one sentence**: The paper reports the first programmable condensates built with gamma-modified peptide nucleic acid (γPNA) incorporated into DNA nanostar scaffolds, which confers nuclease resistance and stabilizes hybrid droplets in nuclease-rich conditions.
- **In plain words**: Cells sometimes gather molecules into droplet-like compartments without a membrane, and scientists build similar droplets from DNA. DNA droplets break down when enzymes that chop up DNA are present, which limits their use. This paper swaps part of the DNA for a synthetic look-alike called peptide nucleic acid, which enzymes cannot easily break down, and reports that the resulting droplets survive in enzyme-rich conditions.
- **Why it matters**: Making synthetic droplets that resist enzymes and harsh conditions could matter for designing small reaction chambers that hold and speed up chemical steps. The text only proposes this application (heat-resistant microreactors) as a foresight, so its practical value is not yet shown.
- **Background needed**: - Biomolecular condensates: membraneless droplets that concentrate molecules inside cells.
- DNA nanotechnology: designing DNA strands that self-assemble into shapes and structures; DNA nanostars are branched building blocks.
- Nucleases: enzymes that cut nucleic acids such as DNA, which is why unprotected DNA degrades.
- Peptide nucleic acids (PNAs): synthetic DNA-like molecules with a peptide-like backbone instead of the sugar-phosphate backbone; they resist enzymes and still pair with DNA and RNA.
- Gamma-PNA (γPNA): a variant of PNA with a modified backbone, used here as the stabilizing component.
- Microreactor: a tiny compartment that holds reactants together to speed up reactions. · level: research-level

<details><summary>Original abstract</summary>

Biomolecular condensates are membraneless liquid compartments, which concentrate and sequester key molecules to regulate biochemical activity in the cell. Sequence-programmable, highly-modular synthetic condensates can be designed using the principles of molecular programming to mimic cellular condensate functions for recruiting, organizing and protecting unstable reactants. However, these synthetic nucleic acid-based condensates are limited by their susceptibility to nuclease degradation and instability under harsh conditions, obstacles which limit the field of DNA nanotechnology at large. Peptide nucleic acids (PNAs), synthetic DNA analogs with pseudopeptide backbones instead of phosphodiester backbones, are highly stable even in the absence of counterions, enzyme-resistant, and easily conjugated with peptides, giving them the potential to overcome these stability challenges while retaining the self-assembly capabilities of canonical nucleic acids. In this work, we design and construct the first {gamma}PNA-based programmable condensates. We demonstrate that the incorporation of {gamma}PNA into DNA nanostar scaffolds confers nuclease resistance to otherwise degradable DNA components, effectively stabilizing hybrid condensates in nuclease-rich environments and demonstrating a transferable protective effect. We foresee the application of PNA-based condensates as heat-resistant, droplet-based microreactors capable of concentrating key reactants and accelerating reactions in a highly specific, parallel, and environment-insensitive manner. More broadly, this work is the first demonstration of {gamma}PNA-integration as a strategy for fortification of synthetic nucleic acid nanotechnology systems.

</details>

## Mathematical biology (arXiv)

### [Modularity-preserving growth in neural networks](https://arxiv.org/abs/2612.13240)
*Sarah G\"otz, Hermann Kohlstedt, Wilhelm Braun* · `q-bio.NC` · arXiv:2612.13240v1 · relevance 0.05

- **In one sentence**: Numerical study of two simple biologically inspired rules for growing spatially embedded neural networks, examining how external input, recurrent activity, and structural plasticity shape modularity, hubs, degree distributions and clustering.
- **In plain words**: The paper asks how a network of artificial neurons might grow while keeping its groups (modules) intact, and what shape that growth gives the network. The authors simulate two simple growth models on a computer. The first keeps the modules set by its external input as it grows, but does not produce hubs (highly connected nodes). The second adds rules that lead to hubs, with degree and clustering showing power-law behavior, and removing any one growth rule breaks stable growth.
- **Why it matters**: It links the growth of neural networks to network features often seen in real brains, and the authors suggest it may inform future energy-efficient, materials-based computing. The text does not show that these ideas work for hardware, so that link remains speculative.
- **Background needed**: - Modules: groups of nodes that connect densely within themselves and sparsely to others.
- Hubs: nodes with unusually many connections; their presence is common in empirical neural networks.
- Degree distribution: how many connections nodes typically have; a power law means a few nodes have very many and most have few.
- Clustering coefficient: how often a node's neighbours are also connected to each other.
- Spatial embedding: nodes placed in physical space, so connection likelihood can depend on distance.
- Structural plasticity: the creation and removal of connections over time, as opposed to only changing connection strengths.
- Numerical study: results come from computer simulations rather than analytic proofs or experiments. · level: research-level

<details><summary>Original abstract</summary>

We numerically study two elementary biologically inspired models for growing neural networks, focusing on the interplay of spatial embedding, recurrent activity, external inputs and structural plasticity. The first model is shown to maintain the modules set by its external input while it grows. We argue that this model, albeit capable of forming stable modules, cannot form hubs and therefore does not show statistical signatures of many empirical neural networks. The second model is designed to alleviate this problem, and we show that the degree distribution and the dependence of the clustering coefficient on degree exhibit power-law behavior. Removing the growth mechanisms one at a time shows that each of them is needed for continued growth with stable mod- ules. Finally, the presented models of neural network growth are discussed in the context of future energy-efficient computing architectures, emphasizing the potential of materials-based networks growing in response to external stimuli. Overall, our results indicate that empirically relevant network organization arises less from any single growth rule than from balancing activity-dependent expansion, functional recruitment of new neurons, and the selective formation of intermodular hub connections.

</details>

### [Bioaugmented remediation as an environmentally transmitted infection: Threshold dynamics and dosing control](https://arxiv.org/abs/2612.12998)
*Arnav Krishnan, Mohan Parthasarathy, Padmanabhan Seshaiyer* · `q-bio.PE` · arXiv:2612.12998v1 · relevance 0.04

- **In one sentence**: A compartmental model treats the pollutant-degrading bacteria in bioaugmented remediation as hosts of an environmentally transmitted infection, with a pollutant-like agent and a lysis-released toxin acting as the transmitting agents, and analyzes threshold dynamics, equilibria, and optimal dosing control.
- **In plain words**: Cleaning up polluted water sometimes involves adding bacteria that eat the pollutant, but the pollutant can poison those same bacteria. This paper builds a mathematical model that treats the poisoning as a kind of disease spreading through the bacterial population via the environment. The authors prove the model's basic behavior, find a threshold that decides whether the poisoning persists, and test dosing strategies for a protective agent and for the pollutant-removal process in simulations.
- **Why it matters**: Bioaugmentation is a practical environmental cleanup method, and the paper offers a way to think about why it can fail and how to dose it. The results are from a theoretical model with illustrative parameters, so their real-world relevance depends on whether the parameters can be measured in actual systems; the text says identifiability was tested against contaminant measurements, but no field validation is described.
- **Background needed**: - Bioaugmentation: adding pollutant-eating microbes to contaminated water to speed cleanup.
- Compartmental model: a system of equations that tracks groups (here susceptible, intoxicated, and resistant bacteria) and how they move between groups.
- Environmentally transmitted infection: a disease passed through a shared environment (like water) rather than directly between hosts.
- Basic reproduction number: a threshold value; if it is above one, the infection can take hold and persist, and if below one, it dies out.
- Endemic vs. disease-free equilibrium: a steady state where the infection persists, versus one where it is absent.
- Local vs. global stability: whether the system returns to a steady state after a small nudge, or from any starting point.
- Pontryagin's maximum principle: a standard optimal-control method for choosing a dosing schedule over time that minimizes a stated cost.
- Sensitivity and identifiability analysis: checking which parameters most affect results and whether they can be recovered from data. · level: research-level

<details><summary>Original abstract</summary>

Bioaugmentation adds pollutant-degrading bacteria to contaminated water, but the contamination they are meant to remove can also damage them. We model this feedback as an environmentally transmitted infection of the degrader population. Susceptible, intoxicated, and resistant bacteria are coupled to two environmental agents: a pollutant-equivalent agent that intoxicated cells shed and healthy cells consume, and a toxin that intoxicated cells release when they lyse and that decays only abiotically. The pollutant thus behaves like an environmental pathogen whose hosts also remove it. Solutions exist globally, remain nonnegative, and are bounded. The basic reproduction number is the sum of a pollutant contribution and a toxin contribution. A unique endemic equilibrium exists if and only if this number exceeds one, and the disease-free equilibrium is locally stable when it is below one and globally stable under a stronger sufficient condition. Because hosts take up the pollutant, the pollutant contribution increases with host density but stays bounded, whereas the toxin contribution is proportional to host density. In simulations at illustrative parameters, host uptake lowers the pollutant contribution and the toxin pathway accounts for nearly all of the reproduction number. Without treatment, solutions oscillate; removing toxin toxicity alone restores the disease-free state. A protective agent, analogous to vaccination, moves susceptible cells into a resistant class that still degrades pollutant but does not reproduce. Constant dosing can bring the controlled reproduction number below one, but high doses deplete the biomass. A time-varying schedule computed from Pontryagin's maximum principle lowers a finite-horizon objective relative to the best constant dose. Sensitivity and identifiability analyses rank the parameters and test their recovery from contaminant measurements.

</details>

## Epidemiology

### [Laundered Deaths: Reverse Causation, Estimands and the Implausible Hazard of Stopping GLP-1 Receptor Agonists](https://www.medrxiv.org/content/10.64898/2026.12.08.26369977v1)
*Brophy, J.* · `epidemiology` · medRxiv doi:10.64898/2026.12.08.26369977 v1 · relevance 0.07

- **In one sentence**: A methodological critique arguing that a reported hazard ratio of 4.81 for death after stopping GLP-1 receptor agonists is better explained by reverse causation and immortal-time bias than by loss of drug effect, supported by trial comparison, a worked example and Monte Carlo simulation.
- **In plain words**: Some observational studies found that people with type 2 diabetes who stopped a popular class of diabetes and weight-loss drugs (GLP-1 receptor agonists) had far higher death rates. This paper argues that the striking figure probably reflects why people stopped, not the drug stopping itself. The authors compare the reported result with randomised trial data, work through a small example where the true drug effect is zero, and run computer simulations of a drug that does nothing.
- **Why it matters**: Observational drug studies are widely used to guide prescribing, and this paper shows how a design choice and a link to serious illness could produce a very large apparent harm. The argument is about the study's design rather than new clinical data, so its weight depends on how readers judge the authors' reanalysis and simulations.
- **Background needed**: - Hazard ratio (HR): a ratio of death rates over time between two groups; 4.81 means roughly 4.8 times the rate in the comparison group.
- Reverse causation: when the illness that leads to an outcome also causes the exposure, here serious illness prompting people to stop the drug, so the illness, not the stopping, drives the deaths.
- Immortal time bias: time during which a person must have survived to qualify for a group, which is wrongly credited to that group.
- Target trial: a hypothetical randomised trial that an observational analysis tries to emulate, specifying who is studied, what is compared and when follow-up starts.
- Estimand: the precise quantity a study aims to estimate.
- Monte Carlo simulation: repeated random computer runs with known true answers, used here to test whether a study design can recover a true null effect.
- Randomised trials: the reference standard, because random assignment balances patients' health at the start. · level: research-level

<details><summary>Original abstract</summary>

Background. Observational studies have evaluated the association between drug discontinuation and adverse outcomes. A recent cohort study reported that discontinuing a glucagon-like peptide-1 receptor agonist (GLP-1 RA) in type 2 diabetics was associated with a hazard ratio (HR) of 4.81 for all-cause death. This raises three methodological lessons for drug discontinuation studies. Methods. First, we compared the reported association with the randomised evidence on GLP-1 RAs, using cumulative mortality curves for a trial-like population. Second, we specified the estimand and, in a worked example with exact expected values, compared three ways of allocating person-time to discontinuation. We then defined the corresponding target trial. Third, we used Monte Carlo simulation (100 replications of 10,000 initiators per scenario) of a drug with no effect on any outcome to test whether the study's design and classification rules could reproduce its results. Findings. Inverted, the reported HR implies that continuing treatment reduces all-cause mortality by 79%, against the 12% reduction observed in placebo-controlled randomised trials. Applied to similar GLP-1 RA trial populations, it implies a projected 5-year mortality after stopping of 34%, three times that observed in placebo arms (11%). In the worked example, with no drug effect, the authors' time-split allocation recovered the true rate ratio of 1, whereas assigning discontinuers' earlier follow-up to discontinuation created immortal time favouring discontinuation. In the Monte Carlo simulation, when stopping was unrelated to health, the published design gave HRs of 0.78 to 0.96. When serious illness prompted stopping, it gave HRs of about 2 to 3 for death and near 1 for myocardial infarction or stroke, the pattern seen in the published data. Interpretation. The reported association is better explained by reverse causation, in which deaths that follow illness-driven discontinuation are attributed to the discontinuation, than by loss of drug effect. Studies of discontinuation should check their estimates against randomised evidence, specify the desired estimand and the target trial before analysis, and use simulation to test whether their design can distinguish a true effect of discontinuation from the reasons people stop.

</details>

### [Variant-dependent fecal shedding improves wastewater informed estimation of infectious disease prevalence](https://www.medrxiv.org/content/10.64898/2026.12.04.26369711v1)
*Beckett, S. J.; Cheung, C.; Weitz, J. S.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369711 v1 · relevance 0.06

- **In one sentence**: Compares wastewater-derived COVID-19 prevalence estimates in Scotland against the Community Infection Survey, finding close agreement without fitted parameters and attributing residual differences to variant-specific fecal shedding rates.
- **In plain words**: Estimating how many people in a population currently have an infection is hard when only clinical test results are available, since those miss many mild or symptom-free cases. This paper uses public data from Scotland to check whether the amount of virus found in sewage can track the share of people actually infected, as measured by a large household survey. The authors report that a simple model, with no fitted parameters, agreed with the survey over October 2020 to February 2023, and that the remaining gaps seem to be explained by different viral variants shedding different amounts of virus in stool.
- **Why it matters**: Wastewater monitoring is a cheap way to cover whole communities, so showing it can give quantitative prevalence rather than just a trend matters for public health planning. The variant-dependence finding suggests wastewater models need recalibration as new variants appear, which is a practical caveat for anyone relying on these signals.
- **Background needed**: - Prevalence: the share of a population infected at a given time, which is different from confirmed case counts.
- Community Infection Survey: a large, randomly sampled household testing survey run in the UK, used here as the reference standard.
- Wastewater surveillance: measuring viral genetic material in sewage to infer infection levels in the contributing population.
- Fecal shedding: how much virus a person releases in stool, which varies by infection and by viral variant.
- Quasi-steady state approximation: a simplifying mathematical assumption that the system changes slowly enough to be treated as near equilibrium.
- Zero-shot, parameter-free: the model was applied without tuning its settings to the survey data.
- Genomic surveillance: sequencing viral genomes to track which variants are circulating. · level: intermediate

<details><summary>Original abstract</summary>

Real-time disease prevalence is challenging to estimate, hampering outbreak response efforts. Clinical cases can under-ascertain disease prevalence because they are biased by test availability, uptake, and towards symptomatic carriers. Community wastewater monitoring offers an alternative approach to estimate disease prevalence at scale. However, there are relatively few direct comparisons between wastewater-inferred and appropriately weighted community surveys, raising questions on whether wastewater signals can be used as more than qualitative indicators of spread and, instead, as real-time proxies for infection prevalence. Here, we utilize publicly available data in Scotland to aggregate and compare wastewater-inferred prevalence against large-scale household surveys of COVID-19. Leveraging a quasi-steady state approximation, we show zero-shot, parameter-free concordance between a wastewater-derived prevalence model compared against Community Infection Survey data in Scotland between October 3, 2020 and February 28, 2023. We then show that differences between wastewater and community survey signals can be explained in terms of differences in shedding rates associated with different viral variants. Our results support the need for calibrating wastewater based epidemiological studies against contemporary viral infections, supporting an integrated wastewater, household survey, and genomic surveillance approach to assessing population-level disease prevalence estimates.

</details>

## Infectious diseases

### [Rapid LAMP Assay Development for Diverse Viral Threats using Machine Learning-Guided Primer Design](https://www.medrxiv.org/content/10.64898/2026.12.07.26369868v1)
*Levine, Z. C.; Abay, T.; Siddiqui, S. M. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.07.26369868 v1 · relevance 0.07

- **In one sentence**: A high-throughput platform and machine-learning model are used to design and predict performance of loop-mediated isothermal amplification (LAMP) primers for mpox, Lassa virus, and other pathogens, with evaluation against qPCR.
- **In plain words**: When a new outbreak hits, test kits need to be designed fast and still work even when the virus varies from one sample to another. This paper describes designing a simple, portable LAMP test during the 2025 mpox outbreak in Sierra Leone, which matched the standard lab test in most samples, and a harder effort for Lassa virus, which matched well only for samples with high virus levels. The authors also built a large experimental dataset and a machine-learning model to predict which test designs will work quickly.
- **Why it matters**: Faster, adaptable test design could matter for outbreak response in places without lab equipment, but the reported Lassa results were modest overall (53% concordance), so the approach is not yet shown to be dependable across diverse viruses. The machine-learning part is a predictive tool whose usefulness for other pathogens is claimed rather than demonstrated in this text.
- **Background needed**: - LAMP: a DNA-copying method that runs at a single constant temperature, without the thermal cycling machines that PCR needs.
- Primers: short DNA strands that mark where copying begins; LAMP uses several sets, which makes design hard.
- qPCR / RT-qPCR: the standard laboratory test used here as the reference; RT means it first converts viral RNA to DNA.
- Concordance: the percentage of samples where the new test and the reference agree.
- Ct value: the cycle number at which a qPCR signal appears; lower Ct means more virus in the sample.
- Tp: the time it takes a LAMP reaction to produce a detectable signal.
- ROC-AUC: a 0–1 score of how well a model separates positives from negatives; 0.5 is chance, 1 is perfect.
- Sequence mismatch: differences between the primer's DNA and the target virus's DNA, which can weaken detection. · level: research-level

<details><summary>Original abstract</summary>

Diagnostics for effective outbreak response must be rapidly designed and deployed at the point-of-need while accommodating pathogen sequence diversity. Loop-mediated isothermal amplification (LAMP) offers rapid, low-equipment nucleic acid detection, but its complex primer architecture makes assay design challenging. Here, we optimized a high-throughput platform to accelerate LAMP assay development and generate large-scale experimental datasets for understanding and predicting LAMP primer performance. During the 2025 Mpox outbreak in Sierra Leone, we rapidly designed primers and incorporated them into an extraction-free, portable LAMP assay that achieved 97.8% and 87.5% concordance with the gold-standard qPCR on extracted DNA and direct clinical lesion swabs respectively. For Lassa virus, a highly diverse diagnostic challenge, iterative empirical screening and sequence-guided optimization achieved 53% overall concordance and up to 92.9% concordance to gold-standard RT-qPCR on samples with high viral loads (Ct <30). To identify general determinants of LAMP performance, we designed and tested a synthetic library of over 100,000 LAMP reactions, and found that target abundance, primer identity, and mismatch position strongly influence amplification. We leveraged these data to train a machine-learning (ML) model to predict rapid amplification (Tp <30 min) with ROC-AUC of 0.875 (95% CI, 0.866-0.883) and rank primer sets by amplification speed (Spearman {rho} = 0.739, 95% CI, 0.724-0.754). Together, these advances establish the GLAMP (Guided LAMP) primer design platform, an empirically informed framework for scalable diversity-aware LAMP assay design across any pathogen.

</details>

### [seropredictor: an open-source tool for the joint estimation of antibody kinetics and time-since-infection from serological data](https://www.medrxiv.org/content/10.64898/2026.12.07.26369621v1)
*Bongiovanni, F.; Yman, V.; Smith, L. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.07.26369621 v1 · relevance 0.04

- **In one sentence**: The paper presents seropredictor, an open-source R package that uses a hierarchical Bayesian model (implemented in Stan) with a bi-phasic antibody decay model to jointly estimate antibody kinetics and time-since-infection from serological titre data.
- **In plain words**: Antibody levels in a blood sample can hint at when a person was last infected, but antibodies rise and fall at different rates in different people. This paper describes a free software tool that models these individual differences and estimates how long ago an infection likely happened. The authors tested it on blood samples from patients with malaria (Plasmodium falciparum) and typhoid-causing Salmonella, plus simulated data, and report that it recovered timing reliably.
- **Why it matters**: Estimating when infections occurred from antibody data could help public health teams work out infection rates and attack rates without needing frequent testing. The text reports that the authors also identified sources of bias, such as sampling timing and the choice of prior, which matter for anyone applying the tool; how well it performs on other diseases is not shown in the summary.
- **Background needed**: - Antibody titre: a measure of how much of a specific antibody is in a blood sample, usually reported as a dilution level.
- Time-since-infection (TSI): how long ago a person was infected, inferred from their antibody levels.
- Antibody kinetics: how antibody levels rise after infection and fall over time.
- Bi-phasic decay: antibodies fall quickly at first and then more slowly, modelled as two stages.
- Hierarchical Bayesian model: a statistical approach that estimates patient-level values while sharing information across the whole group, and combines prior assumptions with data.
- Stan: a probabilistic programming language for fitting such models; R is a common statistics programming environment.
- Incidence and attack rate: measures of how often new infections occur in a population. · level: research-level

<details><summary>Original abstract</summary>

Serological measures of antibody titres can provide information on immunity to disease and allow for inference of time-since-infection (TSI). Traditional serological methods for characterising infection history do not account for individual variation in antibody titres, while current, more advanced methods can be less accessible because of complex algorithms or designs tailored to specific datasets and diseases. To address these challenges, we created an open-source R package called seropredictor that uses a hierarchical Bayesian framework in Stan, built on a mechanistic bi-phasic decay model to both infer antibody kinetic dynamics and estimate TSI for a cohort of individuals. Using two serological samples from patients with Plasmodium falciparum and typhoidal Salmonella infections, together with simulated data, we show that seropredictor reliably recovers TSI across pathogen types and different types of antibody measurement. Additionally, we outline potential sources of bias in estimates, such as sample timing, intervals between samples, and the choice of prior when predicting TSI. Our analysis outlines key considerations for users of seropredictor to ensure reliable TSI estimation. Our study highlights seropredictor as a robust and flexible tool adaptable to different diseases for accurately inferring infections even with limited serological data. This open-source framework helps users extract information on immune responses and the relationship between antibody levels and infection time, with potential applications for calculating epidemiological measures such as incidence and attack rate.

</details>

## Public and global health

### [Automated genomic surveillance report cards to enable pathogen control and elimination exemplified by cholera](https://www.medrxiv.org/content/10.64898/2026.12.07.26369863v1)
*Naughton, E. P.; Kasonde, M.; Coghlan, A. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.07.26369863 v1 · relevance 0.12

- **In one sentence**: The paper presents VibReport, an open-source tool that turns Pathogenwatch genomic analysis output for Vibrio cholerae into four tiered report cards, checking genomes against the GTFCC genomic definition for epidemic cholera.
- **In plain words**: Cholera is a diarrhoeal disease that several countries aim to eliminate by 2030. This paper describes a free software tool, VibReport, that takes the results of a standard genome-analysis run on cholera bacteria and turns them into short, readable reports for different audiences, from a one-page summary to a detailed technical document. The reports compare each bacterial genome against an international definition of epidemic cholera, which bears on whether a country can be declared free of the disease.
- **Why it matters**: Genome sequencing is getting cheaper, but its value depends on whether health officials can act on it, and this work targets that gap. The authors say the reporting approach could extend to any pathogen that has a genomic case definition, though the text does not show this being tested beyond cholera.
- **Background needed**: - Genomic surveillance: routinely sequencing the DNA of pathogens from cases to track outbreaks and spread.
- Vibrio cholerae: the bacterium that causes cholera.
- Pathogenwatch: an online platform that analyses bacterial genome data.
- GTFCC (Global Task Force on Cholera Control): an international body whose guidelines include genomic definitions of epidemic cholera.
- Genomic case definition: a rule based on DNA features that decides whether a sample counts as part of an epidemic strain.
- Elimination target: a goal of ending local transmission, here set for 2030 for several vaccine-preventable diseases. · level: intermediate

<details><summary>Original abstract</summary>

Falling sequencing costs have made pathogen genomic surveillance increasingly attainable, but its true value depends on whether genomic data reach decision-makers in formats that inform actionable decisions. Several vaccine-preventable diseases, including cholera, are targeted for elimination by 2030. Meeting such targets requires genomic evidence to be interpretable by public health teams and decision-makers, not by bioinformaticians alone. Genomic definitions have been incorporated into international cholera control guidelines by the Global Task Force on Cholera Control (GTFCC), offering an opportunity to use genomic reporting to support data-driven public health decision-making. Here, we use cholera as the exemplar for genomic reporting in support of pathogen elimination by presenting VibReport, an open-source application that converts the output of a routine analysis in the Pathogenwatch platform, into four 'genomic surveillance report cards', tailored to distinct audiences, from one-page Executive Summaries to exhaustive reports. Crucially, our reports assess Vibrio cholerae genomes against the GTFCC definition for epidemic cholera, with direct implications for a country's cholera-free status. Together, Pathogenwatch and VibReport lower the barrier to using genomics to inform and report on cholera outbreaks, with VibReport's reporting framework being applicable to any pathogen for which a genomic case definition exists.

</details>

### [Cost-Effectiveness of Ibogaine-Assisted Therapy Compared With Methadone and Buprenorphine for Opioid Use Disorder: A US Medicaid Perspective](https://www.medrxiv.org/content/10.64898/2026.12.05.26369517v1)
*Marseille, E.; Bertozzi, S. M.; Kahn, J. G.* · `health economics` · medRxiv doi:10.64898/2026.12.05.26369517 v1 · relevance 0.07

- **In one sentence**: A three-arm, six-state Markov cohort model compares ibogaine-assisted therapy with methadone and buprenorphine for opioid use disorder from a US Medicaid perspective, including expected value of perfect and sample information.
- **In plain words**: The paper asks whether a single ibogaine-assisted treatment session for opioid addiction is worth its cost to the US Medicaid public insurance program, compared with long-running methadone or buprenorphine maintenance. The authors built a computer simulation of a cohort of adults starting treatment at age 40 and tested how the answer changes with the time horizon and with how long patients stay off opioids. At 12 months and at 5 years, ibogaine was not cost-effective, with methadone preferred; it only becomes favorable at about 20 years, and only if abstinence keeps lasting well past the first year.
- **Why it matters**: Ibogaine is a psychoactive plant compound drawing interest as a rapid addiction treatment, and the result depends heavily on abstinence beyond the first year, which is poorly measured in current evidence. The paper's point that trials should follow all enrolled participants for longer is a practical guide for future research, though the findings rest on modeled inputs from two observational series.
- **Background needed**: - Opioid use disorder: addiction to opioids such as heroin or prescription painkillers.
- Methadone and buprenorphine: long-term medications that reduce withdrawal and cravings; standard care.
- Ibogaine: a plant-derived psychoactive compound studied as a possible one-time addiction treatment; it carries cardiac safety risks and is not approved for this use in the US.
- Medicaid: the US government health insurance program for low-income people, here the payer whose costs are counted.
- Markov model: a simulation that moves a cohort through health states (e.g., abstinent, relapsed, dead) in fixed time steps.
- QALY (quality-adjusted life-year): one year of life in full health; used to compare benefits.
- Net monetary benefit: benefit valued in dollars minus cost, at a set price per QALY ($100,000 here).
- EVPI / EVSI: expected value of perfect information (value of eliminating all uncertainty) and of sample information (value of a specific future study). · level: research-level

<details><summary>Original abstract</summary>

Objectives: To estimate the cost-effectiveness of ibogaine-assisted therapy (IAT) compared with methadone and buprenorphine for opioid use disorder from a US Medicaid perspective, and the value of further research. Methods: Three-arm, six-state Markov cohort model of adults starting treatment at age 40. Abstinence after IAT follows a relapse curve set so that 29.5% of all who start IAT remain abstinent at 12 months, pooled from the two observational series with 12-month follow-up; a durability input governs abstinence beyond 12 months. The ibogaine price was assumed to be $5,000 per course. Outcomes were net monetary benefit (NMB) at $100,000 per quality-adjusted life-year (QALY) at 12 months, 5 and 20 years, and the expected value of perfect and sample information. Results: At 12 months IAT cost $11,420 more than methadone for 0.0217 fewer QALYs and was not cost-effective at any price, including zero. At 5 years methadone remained preferred, by $5,149. If abstinence continues to decline along the fitted curve, IAT overtakes methadone at 6.7 years and exceeds its NMB by $33,790 at 20 years; if abstinence ended at 12 months, methadone would be preferred at every horizon. IAT and methadone tie at 5 years if 32.7% of all who start IAT remain abstinent at 12 months, and at 20 years if 20.5% do. Per-person EVPI was $4,240 (5 years) and $4,991 (20 years), of which abstinence at 12 months accounted for 48% and 30%, respectively. Extending follow-up of a 200-person study from 12 to 24 months raised its value from $1,027 to $1,453 per future patient for a 20-year decision. Conclusions: IAT is not cost-effective for Medicaid at 12 months or 5 years and becomes so at longer horizons only if abstinence persists well beyond 12 months. Trials should measure continuous abstinence among all who start treatment and follow participants beyond the endpoint that licensure requires.

</details>

## Psychiatry and neurology

### [PPP2R5D-related parkinsonism: results from a large global multi-ancestry analysis](https://www.medrxiv.org/content/10.64898/2026.12.08.26368981v1)
*Keller Sarmiento, I. J.; Bovenzi, R.; Cogan, G. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.08.26368981 v1 · relevance 0.15

- **In one sentence**: A multi-ancestry genetic screen of about 50,000 people with Parkinson's disease links rare pathogenic PPP2R5D variants to a early-onset, levodopa-responsive parkinsonism phenotype, often without the features of Jordan syndrome.
- **In plain words**: Researchers looked for rare changes in a gene called PPP2R5D in a very large group of people with Parkinson's disease from many ancestral backgrounds, and compared them with healthy controls. They found harmful versions of the gene in 23 people, who mostly developed movement symptoms before age 50. Most of those with available records responded to levodopa, a standard Parkinson's medicine, and the few treated with deep-brain stimulation (an implanted electrical device) benefited.
- **Why it matters**: Carrying a PPP2R5D variant is rare here (about 0.046% of the Parkinson's group), but the authors argue it should be checked in people with early-onset Parkinson's, since it may change diagnosis and treatment choices. The link is supported by a sizable cohort, though the small number of carriers and incomplete clinical records limit how firmly the picture can be drawn.
- **Background needed**: - Parkinsonism: a group of movement symptoms (slowness, stiffness, tremor) like those of Parkinson's disease.
- PPP2R5D: a gene that helps regulate protein activity in cells; harmful variants are known to cause Jordan syndrome, a developmental disorder with intellectual disability, autism and epilepsy.
- Pathogenic / likely pathogenic variant: a genetic change judged likely to cause disease; "variant of uncertain significance" means its effect is not yet known.
- Missense variant: a change that swaps one building block of a protein; loss-of-function variant: one that likely disables the gene.
- Early-onset: symptoms starting before about age 50.
- Levodopa: a drug that replaces the brain chemical dopamine; "levodopa-responsive" means symptoms improve on it.
- Deep-brain stimulation: surgically implanted electrodes that send electrical pulses to brain circuits.
- Cohort study: following or examining a defined group of people to look for patterns. · level: research-level

<details><summary>Original abstract</summary>

Background: Pathogenic variants in PPP2R5D are known to cause Jordan syndrome, a neurodevelopmental disorder featuring intellectual disability, autism spectrum disorder, and epilepsy. Parkinsonism has been described in a small number of individuals. Objective: Here, we report the identification of PPP2R5D pathogenic or likely pathogenic variants in a large global Parkinson's disease cohort and define the genetic and clinical spectrum of PPP2R5D-related parkinsonism. Methods: We screened for exonic and splice-site PPP2R5D variants in 50,304 individuals with Parkinson's Disease across 11 ancestries from the Global Parkinson's Genetics Program, the Parkinson's Foundation PD GENEration study, and the Paris Brain Institute cohorts, and 15,312 controls from the Global Parkinson's Genetics Program. Results: Seven pathogenic or likely pathogenic missense variants were identified in 23 unrelated individuals with Parkinson's Disease (0.046%). Three additional missense variants of uncertain significance located within mutational hotspots and two predicted loss-of-function variants were identified in five individuals with PD and prioritized for further phenotypic characterization. Among pathogenic and likely pathogenic variant carriers, 87% (20/23) had early-onset parkinsonism (before age 50 years). Levodopa responsiveness was documented in all individuals with available data. Clinical benefit from deep-brain stimulation was reported in all three treated individuals with available outcome data. Clinical features of Jordan Syndrome were reported in 12 out of 16 individuals with available data (75%). Conclusions: Our study represents a large-scale, multi-ancestry characterization of PPP2R5D-related parkinsonism, showing that it frequently presents as an early-onset, levodopa-responsive parkinsonism phenotype, sometimes in the absence of Jordan syndrome features. These findings support inclusion of PPP2R5D in the diagnostic work-up of early-onset Parkinson's Disease.

</details>

### [Fast α-synuclein seeding kinetics and amyloid-β co-pathology predict accelerated cognitive decline in Parkinson's Disease: A Cross-Sectional and Longitudinal Analysis](https://www.medrxiv.org/content/10.64898/2026.12.07.26369817v1)
*Zeynali, M.; Xiao, B.; Hien Ng, J. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.07.26369817 v1 · relevance 0.10

- **In one sentence**: In Parkinson's disease patients from the PPMI cohort, faster cerebrospinal fluid α-synuclein seeding (time to threshold in seed amplification assays) was associated with lower Alzheimer-type CSF biomarkers, and the subgroup with both fast seeding and amyloid-β positivity showed steeper MoCA cognitive decline over 10 years.
- **In plain words**: This study looks at whether how quickly a spinal-fluid test detects abnormal clumps of α-synuclein protein in Parkinson's patients relates to markers of Alzheimer's-type changes in the brain. Across about 931 patients, faster test results were linked to lower levels of several Alzheimer-related spinal-fluid markers. Patients who had both fast results and amyloid-β positivity declined more quickly on a memory and thinking test over 10 years than similar patients with slower results.</plain>
<parameter name="why">It suggests that measuring the speed of a seeding test, not just whether it is positive, might help sort Parkinson's patients into subgroups with different cognitive outlooks, which could matter for precision medicine. Its relevance to clinical practice is still uncertain: the abstract reports an association within one cohort, and the subgroup difference (-0.34 vs -0.18 points/year) is modest and not yet validated in independent groups.</plain>
<parameter name="background">- Parkinson's disease (PD) is a brain disorder involving clumping of α-synuclein protein; Alzheimer's disease (AD) involves amyloid-β and tau protein changes.
- Seed amplification assays (SAAs) copy and amplify misfolded protein "seeds" in a lab test; the time it takes to reach a threshold (TTT) is a quantitative measure of how fast seeding happens.
- Amyloid-β (Aβ42, Aβ40) and tau (t-tau, p-tau181) are measured in cerebrospinal fluid (CSF), the fluid around the brain and spinal cord.
- MoCA is a standard screening test for cognitive (thinking and memory) function.
- PPMI is a large public research cohort of Parkinson's patients followed over time.
- Odds ratios (ORs) below 1 mean lower odds of the marker in the group; linear mixed models track changes over repeated visits.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Background: Parkinson's disease (PD) heterogeneity may stem from interactions between -synuclein aggregation and Alzheimer's disease (AD) co-pathologies. Quantitative kinetic measures from cerebrospinal fluid (CSF) -synuclein seed amplification assays (SAAs), such as time to threshold (TTT), may capture biologically meaningful variation beyond binary positivity. However, the relationship between SAA-derived kinetics and AD biomarkers in PD remains unclear. We investigated cross-sectional and longitudinal associations between TTT and AD biomarkers in PD. We also assessed whether any novel biomarker-based PD subtype shows more severe progression. Methods: Baseline CSF AD biomarkers (A{beta}42, A{beta}40, t-tau, p-tau181) were compared across SAA qualitative (positive/negative) and quantitative (Fast/Slow TTT) groups. Linear mixed models were used to evaluate the longitudinal changes in AD biomarkers across SAA quantitative groups and disease trajectories for the potentially biological PD subtype. Findings: Among 931 idiopathic PD patients (Projects 125 and 159, n = 510; Project 283, n = 890) from the PPMI cohort, lower A{beta}42, A{beta}40, t-tau, and p-tau181 levels were significantly associated with the fast TTT group (all ORs<1, p<0.05). These biomarkers remained significantly lower in the fast TTT group across all available follow-up visits. Clinically, the subgroup with simultaneous A{beta} positivity and fast TTT showed a significantly steeper decline in MoCA scores than the A{beta}-positive/slow TTT group over 10 years of follow-up (-0.34 vs -0.18 points/year, p=0.016). Interpretation: Fast -synuclein seeding kinetics in PD were significantly associated with A{beta} positivity. This may help identify a potentially distinct biological PD subtype with concurrent fast TTT and A{beta} positivity that predicts aggressive cognitive decline over 10 years, supporting biomarker-based stratification for precision medicine.

</details>

## Oncology

### [The burden of cancer in Africa in 2024 and projected burden to 2050: a country-level analysis of GLOBOCAN estimates for 54 African countries and territories](https://www.medrxiv.org/content/10.64898/2026.12.07.26369830v1)
*Mate, O.; Ibrahim, B.; Mohammed, S.-a. H. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.07.26369830 v1 · relevance 0.07

- **In one sentence**: A country-level analysis of GLOBOCAN 2024 estimates for 54 African countries and territories, reporting 2024 cancer incidence, mortality, sex and site patterns, and demography-only projections of burden to 2050.
- **In plain words**: This paper looks at how many people in Africa got cancer and died from it in 2024, using new international estimates for each country. It also asks what would happen by 2050 if only population growth and ageing changed, with disease rates per age group held the same. The authors found about 1.2 million new cases and 726,000 deaths in 2024, and projected roughly double both by 2050 on demographics alone.
- **Why it matters**: Earlier continental estimates for Africa relied on older GLOBOCAN releases, so updated country-level figures can inform health planning for screening, treatment and palliative care. The projections are purely demographic, so they show the pressure from population change rather than forecasts of actual future rates.
- **Background needed**: - GLOBOCAN: the International Agency for Research on Cancer's periodic global estimates of cancer cases and deaths by country.
- Incidence: number of new cancer diagnoses; mortality: number of deaths.
- Age-standardized rate (ASR): a rate adjusted to a standard age structure so countries with different age profiles can be compared, per 100,000 people.
- Mortality-to-incidence ratio (MIR): deaths divided by new cases; a higher value roughly indicates lower survival.
- Demographic projection: holds today's age-specific rates fixed and changes only population size and age structure.
- Registration: systematic recording of cancer cases, which is often incomplete in low-resource settings, so estimates carry uncertainty. · level: intermediate

<details><summary>Original abstract</summary>

Background: Cancer is an increasing cause of premature death in Africa, but continental estimates rely on earlier GLOBOCAN releases. We used GLOBOCAN 2024 to describe the cancer burden in Africa by country, UN sub-region, sex and cancer site, and to quantify how population growth and ageing alone would change it by 2050. Methods: We analyzed GLOBOCAN 2024 estimates from the Global Cancer Observatory for 54 African countries and territories: new cases, deaths, age-standardized rates (ASR), projections to 2050, 35 cancer sites and deaths by sex. We calculated mortality-to-incidence ratios (MIR), male:female death ratios and projected changes. Projections hold 2024 age-specific rates constant, reflecting demographic change only. Results: In 2024 Africa had 1,215,256 new cancer cases and 726,250 deaths (MIR 0.60). Five countries (Nigeria, Egypt, South Africa, Ethiopia and Algeria) accounted for 44.7% of cases. National incidence ASR ranged from 54.5 to 266.3 and mortality ASR from 36.3 to 181.6 per 100,000. Breast (19.0% of cases), cervical, prostate, colorectal and liver cancers were most frequent. Women accounted for 53.9% of deaths; male predominance was largely confined to Northern Africa. By 2050, annual cases would reach 2.64 million (+118%) and deaths 1.64 million (+125%), with the fastest growth in Eastern and Middle Africa. Conclusions: On demographic trends alone, cancer cases and deaths in Africa would more than double. Absolute burden and age-standardized risk are concentrated in different countries, so planning should consider both. Priorities are stronger registration, prevention, early detection of breast and cervical cancer, and expanded treatment and palliative capacity.

</details>

## Health informatics and medical AI

### [A Multimuscle Surface EMG Study Relating Perceived Fatigue and Clinician-Rated Muscle Tightness During Isometric Contraction](https://www.medrxiv.org/content/10.64898/2026.12.09.26368929v1)
*Lim, J.; Lu, L.; Goonewardena, K. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.09.26368929 v1 · relevance 0.05

- **In one sentence**: A multi-muscle surface EMG study of 40 people performing an isometric task compares participant-reported and clinician-palpated muscle fatigue, and tests machine-learning classifiers and regression models that predict those assessments from sEMG features.
- **In plain words**: Muscle fatigue is usually judged by asking people how tired they feel or by a clinician pressing on the muscle, and both methods are subjective and only occasional. This study recorded electrical activity from nine arm and shoulder muscles in 40 people holding a steady contraction, and asked both the participants and clinicians to rank which muscles felt most fatigued. The authors report that the two rankings differed significantly, and that computer models built on the muscle electrical signals could sort fatigued from non-fatigued muscles, more accurately for the clinicians' judgments than for the participants' own.
- **Why it matters**: Objective, continuous measures of fatigue could support rehabilitation, ergonomics, or workplace monitoring, where current judgments are inconsistent. The text does not show clinical use, so its practical value remains untested here.
- **Background needed**: - Surface EMG (sEMG): electrodes on the skin record the electrical activity that muscles produce when they contract.
- Isometric contraction: a muscle works hard without changing length, such as pushing against a fixed object.
- Palpation: a clinician feeling a muscle with the hands to judge tightness.
- Machine-learning classifier: a model trained on labeled examples to sort new cases into categories (here, fatigued or not).
- AUC-ROC: a 0 to 1 score of how well a classifier separates two groups; 0.5 is chance, 1.0 is perfect.
- Regression and mean absolute error (MAE): predicting a numeric score; MAE is the average size of the prediction error, lower is better.
- Rank-based test: a statistical test comparing orderings rather than raw values. · level: intermediate

<details><summary>Original abstract</summary>

Muscle fatigue lacks a universally accepted assessment standard; while commonly used approaches, such as self-report or clinician palpation, are subjective and episodic for continuous monitoring. Surface electromyography (sEMG) provides objective, real-time information but remains underutilized due to poor interpretability, leaving a gap between sensor-derived measures and clinical practice. To address this, we collected high-quality sEMG signals from nine upper-limb muscles in 40 participants performing an isometric task, with fatigue evaluated by both clinicians and participants. First, by comparing post-task top-three fatigue rankings from subjects (SF) and clinicians (CF), we showed using a rank-based test that these rankings differed significantly, demonstrating inconsistency between subjective and clinical perspectives and supporting ranking as a practical means of identifying fatigued versus non-fatigued muscles. Building on this, we identified key sEMG features associated with the two types of fatigue assessment, and trained eight machine learning classifiers to discriminate between fatigued and non-fatigued states. The best area under the receiver operating characteristic curve (AUC-ROC) was 0.878 for CF assessment and 0.753 for SF assessment. We further performed regression analysis to examine associations between sEMG features and CF assessment scores, with the most accurate prediction yielded a mean absolute error (MAE) of 0.107 on the anterior deltoid muscle. These results characterize engineered sEMG features corresponding to perceived fatigue and palpation-based tightness. The study provides a quantitative basis for examining complementary information provided by perception, palpation and electrophysiology on muscle fatigue assessment.

</details>

### [From the computer lab to the clinic: a packaging approach for lifecycle management of AI clinical decision support tools](https://www.medrxiv.org/content/10.64898/2026.12.07.26369834v1)
*Free, R. C.; Ifeajika, N.; Maniatopoulos, G.* · `health informatics` · medRxiv doi:10.64898/2026.12.07.26369834 v1 · relevance 0.04

- **In one sentence**: This paper proposes and feasibility-tests a software "packaging" approach that bundles an AI clinical decision support tool with its data, evidence and metadata so it can be reconstructed, evaluated and updated across the stages from development to post-deployment monitoring.
- **In plain words**: Hospitals rarely adopt AI tools that help doctors make decisions, and part of the reason is technical: a model that works in a research setting is hard to install, check and maintain in a real clinic. The authors built a prototype software tool that wraps an example AI tool, its records and its test evidence into one standardised bundle, and showed that the bundle could be rebuilt and tested on different computers using a made-up (synthetic) dataset. The study shows the idea is technically workable, but it does not show that clinical use would actually improve.
- **Why it matters**: Getting AI tools from the lab into routine care is a widely noted problem, and a standard way to carry information through each stage could make checking, updating and regulatory record-keeping easier. The text does not show real-world benefit, and the test used only synthetic data and one exemplar package, so its practical value is still unproven.
- **Background needed**: - Clinical decision support (CDS): software that suggests or flags things to clinicians, such as risk alerts.
- Translational lifecycle: the path from building a model, to testing it, to installing it in a hospital, to monitoring it afterwards.
- Packaging/serialisation: saving something in a portable, standard format so it can be unpacked and reused elsewhere (similar to a software container or installer).
- Synthetic data: artificial records made to look like patient data, used to test software without privacy risks.
- Provenance: a record of where data, code and results came from.
- Model governance and explainability: rules for who controls and oversees a model, and ways to understand why it makes its outputs.
- Feasibility study: a test of whether something can technically be done, not whether it works well for patients. · level: intermediate

<details><summary>Original abstract</summary>

Objectives Despite their potential to address many challenges facing healthcare, a limited number of algorithmic and artificial intelligence-based clinical decision support tools (AI-CDS) have been deployed in clinical practice. Technical reasons for this extend beyond model development, across evaluation, integration, deployment and post-deployment monitoring. This study explores how a software-driven 'packaging' approach could reduce technical barriers to implementation. Methods A prototype software tool was developed to demonstrate and evaluate the packaging approach, incorporating a tiered serialisation and reconstruction methodology. An exemplar package for AI-CDS was created alongside a synthetic data set to evaluate the technical feasibility. Results Based on existing standards, a package design which can incorporate and manage information and evidence collected across the AI-CDS translational lifecycle was created. Its technical feasibility was demonstrated using the prototype tool. The exemplar AI-CDS package was successfully reconstructed and evaluated across different computational environments using the synthetic data set. Discussion Extrapolating the approach into a software-driven framework could enable information generated during tool development and evaluation to be reused or updated during subsequent stages. Mapping the proposed framework against recognised requirements for healthcare AI implementation identified multiple domains it could support including provenance, validation, explainability, monitoring, model governance and regulatory evidence generation. Conclusion This study demonstrates the feasibility of a packaging approach and explores its potential for reducing technical and implementation barriers that currently limit adoption of AI-CDS. However, further development and subsequent evaluation would be required to determine whether the approach would improve clinical implementation.

</details>

## Econometrics and applied economics

### [Testing the Thermodynamics of Order-Book Economies](https://arxiv.org/abs/2612.11721)
*Ashrita Padigala, Robert S. MacKay* · `physics.soc-ph` · arXiv:2612.11721v1 · relevance 0.08

- **In one sentence**: The paper tests whether the thermodynamic framework of thermal macroeconomics holds in order-book markets, where trades are matched through a central exchange, finding an integrable entropy surface under one contact setup, price convergence rather than maximum entropy under another, and temperature equalisation under financial contact via affiliate-based settlement.
- **In plain words**: The paper asks whether the physics-style rules that describe heat and energy can also describe economies in which buyers and sellers are matched through a central order book, rather than trading in pairs. The authors test this empirically, using a measurement method modelled on calorimetry (measuring heat exchange). They report that some of the predicted quantities can be measured and fit together consistently, but that when two order books are fully connected, prices converge to a common midprice instead of the predicted maximum-entropy state.
- **Why it matters**: It checks whether an axiomatic thermodynamic framework for economies survives a more realistic market structure than the pairwise exchange models used before. The mixed results (a consistent entropy surface, but a failure under full contact that is traced to arbitrage, and recovery under financial contact) are useful for judging where the analogy holds, though the wider significance depends on the framework's broader acceptance, which the text does not establish.
- **Background needed**: - Thermal macroeconomics: an approach that borrows the axioms of classical thermodynamics (energy, entropy, temperature) and applies them to exchange economies.
- Entropy function of state: a quantity fixed by the current condition of a system, not by how it got there; "integrable" means it can be consistently reconstructed from measurements.
- Intensive variables: quantities like temperature that do not depend on system size.
- Calorimetry: measuring heat exchange between bodies; here, an economic analogue of this measurement.
- Order book: a central list of buy and sell offers at quoted prices, matched by the exchange.
- Midprice: the average of the best buy and best sell prices.
- Price arbitrage: profiting from price differences between markets, which pushes prices together.
- Maximum entropy: the most probable, most spread-out distribution of wealth or goods, the thermodynamic equilibrium. · level: research-level

<details><summary>Original abstract</summary>

Thermal macroeconomics (TM) applies the axiomatic structure of classical thermodynamics to exchange economies, predicting that each economy admits an entropy function of state that governs macroscopic behaviour under contact. Previous tests of the framework have focussed primarily on bilateral exchange models in which agents meet pairwise and the outcome of exchanges is chosen from a probability distribution based on utility functions for the agents. We extend the study to order-book economies, where exchange is mediated through a centralised exchange using quoted prices and order-matching rather than pairwise redistribution. The resulting dynamics are not easy to analyse and it is not even clear that the axioms for thermal macroeconomics hold, so we test thermodynamic behaviour empirically. Using a measurement technique that is economically analogous to calorimetry, we show that intensive variables can be measured, and remarkably they yield an integrable entropy surface. On the other hand, under full contact of two order-book economies, where both money and goods may flow between books, cross-book trading is dominated by price arbitrage rather than wealth distribution, and the books converge to a common midprice rather than to maximum entropy. Nonetheless, under financial contact between two order-books using an affiliate-based settlement mechanism, the standard thermodynamic prediction of temperature equalisation is recovered.

</details>

### [The Carbon Cost of Computing: AI, Data Externalities, and Climate Policy](https://arxiv.org/abs/2612.13560)
*Julia M. Schmidt* · `econ.GN` · arXiv:2612.13560v1 · relevance 0.08

- **In one sentence**: A dynamic general-equilibrium model, calibrated to the US, asks how AI adoption changes emissions and the optimal carbon tax when AI uses carbon-intensive compute and unpriced household data, with market power and the data externality left uncorrected.
- **In plain words**: The paper asks whether using AI makes emissions go up, and how a government should price carbon once that is taken into account. The authors build an economic model of the US in which AI services need energy-hungry computing and data that households produce without being paid for it. They report that AI raises emissions in every scenario they consider, and that the best carbon tax is well below the textbook benchmark when other distortions are left in place.
- **Why it matters**: It connects the fast-growing energy use of AI data centres to standard climate policy, and suggests that carbon pricing alone may not be the whole answer when data and market power are also unpriced. The results depend on the model's calibration and assumptions, so they should be read as model-based estimates rather than settled facts.
- **Background needed**: - Carbon tax / Pigouvian benchmark: a tax set equal to the climate damage caused by each tonne of CO2, which would correct the emissions externality on its own.
- Externality: a cost or benefit that falls on people outside a transaction, here climate damage and uncompensated household data.
- Social cost of carbon: the estimated monetary damage from emitting one extra tonne of CO2.
- First best vs. second best: first best means all distortions are fixed; second best means some (like market power or the data externality) remain, so the optimal policy is different.
- Markup: the gap between a firm's price and its cost, a sign of market power.
- General-equilibrium model: a model where all markets interact, calibrated by matching its parameters to real US data. · level: research-level

<details><summary>Original abstract</summary>

How does AI adoption affect emissions and optimal carbon pricing? We develop a dynamic general-equilibrium model in which AI services are produced using carbon-intensive compute and unpriced, household-generated data. Calibrating the model to the United States, we find that AI raises emissions across all productivity scenarios. At the first best, emissions increase by 6.3-22.9 percent, while the social cost of carbon rises to \$24-\$32 per tonne for domestic damages and \$121-\$137 for global damages. A government required to introduce a carbon tax while market power and the data externality remain uncorrected faces a trade-off: carbon taxation reduces climate damages but further restricts the productive use of AI. In our baseline calibration, the welfare-maximizing tax is 62 percent below the first-best Pigouvian benchmark. Combining carbon pricing with a subsidy correcting the GenAI markup and a payment for household-generated data generates welfare gains equivalent to \$152 billion in annual U.S. consumption.

</details>

## Economic theory

### [Selling Information with Social Learning](https://arxiv.org/abs/2612.12506)
*Keita Kuwahara, Tohya Sugano* · `econ.TH` · arXiv:2612.12506v1 · relevance 0.07

- **In one sentence**: A dynamic mechanism-design model in which a seller of information must weigh current revenue against the way buyers' observed past actions erode future demand, with results on commitment and on the revenue of all perfect Bayesian equilibria without commitment.
- **In plain words**: When later customers can watch what earlier customers did, selling them information now can make the product less attractive to customers later. The paper asks how a seller should handle this trade-off: by adding noise to the information, or by serving fewer buyers. The authors find that if the seller can commit to future terms, the best option is to sell full information at a price based only on actions that everyone can see, serving fewer buyers but adding no noise.
- **Why it matters**: The result speaks to a real tension in markets where buyers learn from each other, such as reviews or observed purchases. The text does not say how far the findings extend beyond this model, so their practical reach is unclear from the abstract alone.
- **Background needed**: - Information selling: a seller charges for information about a product's value, not the product itself.
- Social learning: buyers infer private information from earlier buyers' observed actions, such as purchases.
- Commitment: the seller can credibly promise future prices or terms, which changes what is optimal.
- Perfect Bayesian equilibrium: a standard solution concept in games with private information, where each player's strategy is optimal given beliefs updated by Bayes' rule.
- Revenue equivalence (here): the claim that every such equilibrium without commitment yields the same seller revenue. · level: research-level

<details><summary>Original abstract</summary>

When buyers learn from earlier buyers' actions, selling information today can reduce demand tomorrow. To protect future demand, should a seller provide noisier information or serve fewer buyers? In our model, one buyer arrives each period and sees earlier buyers' actions. We show that, when the seller can commit to future offers, the optimal mechanism sells full information at a posted price that depends only on publicly observed actions. The seller thus serves fewer buyers but never adds noise. We also prove that, without commitment, every perfect Bayesian equilibrium yields the same revenue.

</details>

### [When Better AI Negotiators Make Worse Markets](https://arxiv.org/abs/2612.11839)
*Mikayel Sukiasyan* · `econ.TH` · arXiv:2612.11839v1 · relevance 0.06

- **In one sentence**: Theoretical and experimental study of AI delegates in bilateral trade, showing that loyal delegates keep principals candid while socially concerned delegates undermine truthful disclosure, and that frontier language models can reach near-efficient bargaining yet still induce strategic misreporting that lowers welfare under one-sided communication.
- **In plain words**: As AI agents start making economic decisions for people, they need information from those people, but the people may have reasons to shade what they say. The paper builds a general model of this problem and then tests eight leading language models as bargaining agents for buyers and sellers in a simple trading game. When the principals report their values honestly, most of the models get very close to the best possible deal, but once the principals can strategically misreport, the usefulness of talking to the AI drops.
- **Why it matters**: It matters because evaluations of AI agents often assume users' preferences are fixed and honest, which may overstate the economic value of delegation. The argument links AI design to classic mechanism design and information economics, though the text alone does not show how well the experimental results generalize beyond this trading setting.
- **Background needed**: - Delegation: a principal (here a buyer or seller) hands decisions to an agent (the AI delegate) who acts on their behalf.
- Truthful disclosure: whether principals honestly reveal private information such as their willingness to pay or accept.
- Mechanism design: designing the rules of an interaction so that self-interested participants produce good outcomes.
- First best / surplus: the maximum total gain available to buyer and seller combined; capturing 99.5-100% means nearly all of it is realized.
- Strategic disclosure: shading or distorting reports because the information will change the price or terms.
- Coarse message: a very simple, low-information signal, here a single message followed by the option to walk away.
- Bilateral trade: a single buyer and single seller negotiating one exchange. · level: research-level

<details><summary>Original abstract</summary>

As AI agents become capable enough to take over economically meaningful decisions, some of the central challenges of delegation will be economic rather than technological. Delegates must obtain information from principals who have their own incentives over the outcomes that information produces. In a general model of delegation, we show that loyal delegates keep principals candid, whereas adding social concern to AIs undermines truthful disclosure. When mechanism rules can be redesigned, any equilibrium outcome achievable with socially concerned delegates can be implemented with loyal ones and truthful reporting, so social goals belong in the institution. We then examine contemporary language models as an early empirical window into these incentives, testing eight frontier models as delegates in a bilateral trade setting. When principals are candid about their valuations, two rounds of chat bring seven of the eight models close to first best, capturing 99.5-100% of the available surplus, above what human strangers achieve in experiments and on par with human acquaintances in the same game. Yet this cooperative bargaining already creates substantial incentives for strategic disclosure. Because the trading price moves with what a delegate learns, principals gain by shading their reports even when delegates are instructed solely to serve their own side. Holding the seller side and observed bargaining behavior fixed, a one-sided communication equilibrium between buyers and their delegates collapses to a single coarse message plus exit, pushing welfare below what the same models achieve without talking. Evaluations that take user preferences as given may therefore offer an incomplete picture of the economic value of AI delegation.

</details>

## Game theory and algorithmic economics

### [The Complexity of Computing a Unique Nash Equilibrium](https://arxiv.org/abs/2612.13114)
*Abheek Ghosh, Paul W. Goldberg, Alexandros Hollender* · `cs.CC` · arXiv:2612.13114v1 · relevance 0.15

- **In one sentence**: The paper shows that computing the Nash equilibrium of a two-player game (bimatrix game) promised to have exactly one equilibrium is UPPAD-complete, i.e., polynomial-time equivalent to the Unique-End-of-Line problem, via a parsimonious reduction from End-of-Line.
- **In plain words**: The paper looks at a standard puzzle in game theory: finding a stable strategy profile (a Nash equilibrium) in a two-player game. Earlier work showed this is hard in general, but that hardness did not cover games guaranteed to have only one such stable point, so it was unclear whether those were easy. The authors show that this special case is also hard, placing it in a specific complexity class (UPPAD) that is tied to a unique-solution version of a known search problem.
- **Why it matters**: It settles an open question about whether the uniqueness promise makes equilibrium-finding easier, and the text says the result is hard under cryptographic assumptions. It also links this game problem to Unique Sink Orientations and the P-matrix Linear Complementarity Problem, which are studied in optimization and computation; the text does not go beyond these stated links.
- **Background needed**: - Nash equilibrium: a set of strategies where no player gains by changing alone.
- Bimatrix game: a two-player game where each player's payoffs are given in a table.
- Complexity classes: PPAD and UPPAD are groups of search problems believed hard to solve efficiently; "complete" means among the hardest in the group.
- End-of-Line: a standard search problem about following a path in a graph to find an endpoint; its unique-solution version is Unique-End-of-Line.
- Parsimonious reduction: a translation between problems that preserves the number of solutions exactly, so uniqueness carries over.
- Polynomial-time: solvable in a number of steps that grows at a manageable rate with input size. · level: research-level

<details><summary>Original abstract</summary>

The problem of computing a Nash equilibrium has been shown to be PPAD-complete, even in bimatrix games. However, this intractability result does not apply to bimatrix games that are promised to have a unique equilibrium. Indeed, existing results do not preclude the existence of a polynomial-time algorithm for such games. In this work, we show that this problem is UPPAD-complete, namely polynomial-time equivalent to the Unique-End-of-Line problem, instances of End-of-Line that are promised to have a unique solution. This establishes that the problem is hard under some cryptographic assumptions, and at least as hard as solving Unique Sink Orientations and the P-matrix Linear Complementarity Problem. Our main technical contribution is a parsimonious reduction from End-of-Line to Nash equilibrium computation in bimatrix games.

</details>

### [Truthful in Price, Grounded in Words: Proof-Carrying Context Auctions for LLM Advertising](https://arxiv.org/abs/2612.12337)
*Arden Vale, Mira Hollis* · `cs.GT` · arXiv:2612.12337v1 · relevance 0.10

- **In one sentence**: The paper studies "semantic bidding" in LLM advertising auctions, where advertisers can game natural-language context hints alongside their bids, and proposes Proof-Carrying Context Auctions that verify claims against a committed product corpus, rank ads with lower-confidence relevance scores, charge critical prices, and audit claims at random.
- **In plain words**: Some AI chatbots show sponsored ads chosen partly by text the advertiser writes to describe when its ad is relevant, not only by the price it bids. This paper points out that advertisers can word that text to look more relevant without changing how likely a real user is to click, which can help them win and pay less. The authors propose an auction design that checks each advertiser's claims against a fixed product list, scores ads conservatively, and randomly audits claims, and they test the manipulation effect on public benchmark data.
- **Why it matters**: As ads move into AI-generated answers, the rules for who wins ad slots matter for both platforms and users, and this paper shows that price-only truthfulness is not enough once advertisers can influence language. The reported stress test is a simple retrieval setup on one public dataset, so its results indicate the size of the incentive rather than how real advertising markets would behave.</why>
<parameter name="background">- Auction basics: a second-price auction means the winner pays the next-highest bid (or here a critical price); truthfulness means bidding your real value is best.
- Strategyproofness: no advertiser gains by misreporting, and semantic strategyproofness extends this to equivalent wordings.
- Retrieval and ranking: software that finds and orders candidate ads by how well their text matches a user query.
- TF-IDF and embeddings (e.g., BGE-small): standard ways of turning text into numbers to measure similarity; word and character TF-IDF count word or character patterns, while embeddings capture meaning.
- Click probability: the chance a user clicks an ad, which the platform cares about for revenue.
- Lower-confidence scoring: ranking by a cautious estimate of relevance so that unverified boosts count for less.
- Audit deterrence: the idea that random checks make false claims risky enough to discourage them.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

In some large-language-model advertising systems, advertisers submit both a monetary bid and natural-language context hints that influence retrieval and ranking. Truthfulness in the bid alone leaves an incentive to manipulate these hints. In a quality-weighted second-price auction, raising predicted relevance without changing true click probability can increase an advertiser's chance of winning and lower its critical price. We call this \emph{semantic bidding}. We formalize the problem and identify a failure of semantic strategyproofness when equivalent descriptions of the same type yield different payoffs. We then propose \emph{Proof-Carrying Context Auctions} (\PCCA), in which advertisers link targeting claims to a precommitted product corpus. The platform verifies and canonicalizes the claims independently of bids, ranks ads using lower-confidence relevance scores, charges critical prices, and audits accepted claims at random. We establish scalar-bid truthfulness conditional on this processing, an audit deterrence condition, and a welfare bound under calibrated scores. A stress test on 1,548 comparison records from public LLMAdBench data illustrates the incentive to manipulate hints. At equal card/hint weights, copying the user query raises target win rate from 12.5\% to 95.5\% for word TF--IDF, from 12.2\% to 91.9\% for character TF--IDF, and from 7.7\% to 18.7\% for BGE-small. Scoring only committed evidence removes this wording-based gain by construction. We also describe \textsc{CHO-Guard}, a benchmark for evaluating grounded hints under competition. These results show why auction design must account for advertiser control over language as well as price.

</details>

## Mathematical finance

### [The Fundamental Matrix: Diversification, the Square-Root Formula, and Manifolds of Constant Risk](https://arxiv.org/abs/2612.13479)
*Christiane Scholl, Joachim Paulusch* · `math.SG` · arXiv:2612.13479v1 · relevance 0.07

- **In one sentence**: The paper introduces a matrix-valued "fundamental matrix" that encodes the geometry of the manifold of constant-risk portfolios, and uses it to characterise diversification, error bounds for the square-root capital formula, and RORAC-optimal portfolio choice.
- **In plain words**: Banks and insurers often combine the risk capital needed for different business lines using a standard shortcut, the square-root formula, which is only exact in special cases. This paper describes portfolio risk using a geometric object: the set of all portfolio mixes that require exactly one unit of capital, together with a matrix that controls its shape. The authors show how this matrix measures diversification, how far the shortcut can be off, and how it affects choosing a portfolio.
- **Why it matters**: Capital aggregation is central to insurance regulation and bank risk management, so a precise account of when the standard shortcut fails and how large the error can be is practically relevant. The text does not show how the results have been applied in practice, so their real-world impact is unclear from this summary alone.
- **Background needed**: - Risk capital: the amount of money a firm must hold to cover possible losses.
- Square-root formula: a common shortcut that combines line-by-line capital figures using a correlation matrix.
- Elliptical risks: a class of loss distributions for which that shortcut is exact.
- Correlation matrix: a table of how pairs of risks move together.
- Manifold / curvature: the geometric idea of a curved surface; curvature here measures how the capital cost bends as the portfolio changes.
- Finsler geometry: a generalisation of Riemannian geometry, from which the name "fundamental matrix" is borrowed.
- RORAC (return on risk-adjusted capital) and Markowitz optimisation: standard portfolio-choice criteria. · level: research-level

<details><summary>Original abstract</summary>

Aggregating risk capital with the square-root formula and a matrix of tail correlations is standard in insurance regulation and banking, but the formula is exact only in special cases such as elliptical risks. We describe the diversification structure of a portfolio by its manifold of constant risk, the set of all portfolios that require one unit of capital. Its shape is governed by a single matrix-valued function of the portfolio mix, which we call the fundamental matrix after the fundamental tensor of Finsler geometry. Through the fundamental matrix, geometric notions acquire economic meaning: the normal of the manifold is the vector of marginal capital rates, its tangent vectors are capital-neutral reallocations, and its curvature is the second-order capital cost of such reallocations. A risk function never penalises diversification exactly when its fundamental matrix is positive semi-definite everywhere, and without hedges no unit-capital portfolio holds more than one unit of stand-alone capital in any line. In elliptical models the fundamental matrix is the correlation matrix, whatever the risk measure. How fast it changes with the portfolio mix measures the departure from ellipticity; this yields error bounds for the square-root formula and a third-order correction. Finally, the fundamental matrix characterises the RORAC-optimal portfolio. The sensitivity of the optimum to estimation errors, in expected returns and in the fundamental matrix itself, is governed by the curvature of the manifold of constant risk. Markowitz optimisation with a recalibrated fundamental matrix converges quadratically to the true optimum, and the return forgone by steering with a mis-calibrated correlation matrix depends only on the error in the marginal capital rates it implies.

</details>

### [Optimal Minting and Redemption of the Ethena Yield-Bearing Stablecoin](https://arxiv.org/abs/2612.11941)
*Matthew Lorig* · `q-fin.MF` · arXiv:2612.11941v1 · relevance 0.06

- **In one sentence**: This paper extends a stochastic control model of Ethena's delta-neutral stablecoin strategy by adding a crowding effect on the perpetual-spot basis and a fully-invested target driven by investor minting and redemption, and solves the resulting three-dimensional linear-quadratic problem in closed form.
- **In plain words**: This paper studies how Ethena, a crypto protocol that issues the stablecoin USDe, should manage its trading when people constantly mint and redeem that coin. It builds on an earlier model and adds two features: the protocol's own trading is assumed to shrink the profit margin it earns, and the protocol must keep its collateral fully put to work as investor demand changes. The authors solve the model mathematically and describe the optimal trading rule as a simple linear function of the current state.
- **Why it matters**: The text suggests the model could show a natural limit on how large such a strategy can grow before its own trading erodes its returns, which matters for stablecoin design. The text does not report empirical tests, so how well the model matches real markets is unknown from this text alone.
- **Background needed**: - Stablecoin: a crypto token meant to hold a steady value, here USDe, backed by collateral.
- Delta-neutral strategy: holding a crypto asset (stETH) and an offsetting derivative so that price moves roughly cancel out, leaving income from the funding rate.
- Perpetual futures and funding rate: perpetual contracts have no expiry; the funding rate is a periodic payment between long and short traders that tracks the gap (basis) between futures and spot prices.
- Basis mean reversion: the assumption that the basis tends to drift back toward a long-run level.
- Stochastic control: choosing a trading rate over time under random market moves to optimize an objective.
- Linear-quadratic problem and HJB equation: a standard class of control problems with linear dynamics and quadratic costs, solved via the Hamilton–Jacobi–Bellman equation.
- Ansatz: an assumed functional form (here a quadratic) for the value function, whose coefficients are then determined. · level: research-level

<details><summary>Original abstract</summary>

We extend the stochastic control framework of arXiv:2605.11263 for the Ethena delta-neutral yield-generating strategy along two directions. First, we introduce a \textit{crowding effect}: as the protocol's position size $N_t^\gamma$ grows, its own order flow compresses the perpetual-spot basis $D_t^\gamma$, reducing the equilibrium funding rate toward which the basis mean-reverts. This is modeled by replacing the constant long-run basis level $m$ with the endogenous level $m - \beta N_t^\gamma$, where $\beta > 0$ is a crowding parameter. Second, we incorporate the protocol's operational obligation to remain \textit{fully invested} in response to continuous investor minting and redemption of its stablecoin USDe. The target position $Z_t^\gamma$ --- the number of stETH units needed to fully deploy investor collateral --- evolves as a diffusion driven by the current basis level, $\mathrm{d} Z_t^\gamma = (\nu + \delta D_t^\gamma) \mathrm{d} t + \sigma \mathrm{d} B_t$, capturing a constant organic inflow $\nu \geq 0$ together with the empirical tendency for investors to mint (redeem) USDe when funding rates are high (low). The three-dimensional state $(D_t^\gamma, N_t^\gamma, Z_t^\gamma)$ yields a linear-quadratic control problem whose value function is solved explicitly via a ten-coefficient quadratic ansatz for the Hamilton--Jacobi--Bellman equation. The optimal trading rate $\gamma_t^*$ is linear in the state, decomposing into four additive terms: a baseline term, a basis-chasing term, an inventory brake, and a target-tracking term. The crowding parameter $\beta$ enters all four feedback coefficients and induces a natural capacity limit on the protocol's equilibrium position size.

</details>

## Financial markets

### [Learning tilt intensity and direction in end-to-end portfolio optimization with dual-space governance](https://arxiv.org/abs/2612.12578)
*Huijia Wang, Angelos Stefanidis, Zhengyong Jiang et al.* · `q-fin.PM` · arXiv:2612.12578v1 · relevance 0.06

- **In one sentence**: The paper proposes GovE2E, a governed end-to-end portfolio optimization framework that lets training set both how far a portfolio tilts from reference weights and which stocks it overweights, while constraining signal scale drift and style chasing.
- **In plain words**: Investment models often learn a single score per stock and then turn scores into portfolio weights with a fixed formula, which leaves the training process little say over how strongly the portfolio leans away from a neutral benchmark or which stocks it favors. This paper proposes a training setup that lets the model control both of these choices, and adds safeguards so the score stays realistic in size and the portfolio does not pile into popular styles. It reports out-of-sample Sharpe ratio (return per unit of risk) gains over equal weight and four existing methods on the CSI 300 and S&P 500.
- **Why it matters**: The text claims that a fixed scoring-and-scaling step can make tilt intensity nearly constant, and that freeing it creates two specific problems (signal drift and style chasing), which gives a concrete design lesson for learned portfolio models. Its practical value beyond the reported backtests on two markets is not established by the text.
- **Background needed**: - Portfolio weights: the share of money in each stock; a benchmark or reference is often equal weight.
- Tilt: how far a portfolio deviates from its reference weights, and in which direction (overweight or underweight specific stocks).
- End-to-end learning: training a model directly on the final investment objective (a decision loss) rather than first predicting returns and then optimizing separately.
- Two-stage model: a common approach that predicts returns first, then builds the portfolio from those predictions.
- Sharpe ratio: average excess return divided by volatility; higher means better return per unit of risk.
- Style exposure: systematic tilts toward factors such as value or momentum; "style chasing" means the model leans into styles that happened to pay off in training.
- Active risk: risk of a portfolio's returns relative to its benchmark.
- Weight capping: a limit on how large any single position can be. · level: research-level

<details><summary>Original abstract</summary>

End-to-end portfolio optimization trains on a decision loss, so training should decide a portfolio's tilt intensity and direction. The former is how far it tilts from reference weights; the latter, which stocks it overweights. However, if the network outputs only a return signal, which the allocation layer standardizes across stocks with fixed scaling, training cannot set either directly. We show that, before weight capping, tilt intensity is then nearly constant and the direction fixed by the signal. Freeing both requires adjusting weights beyond the signal, raising two problems. First, such adjustments can offset signal changes, letting the signal scale drift from that of realized returns. Second, the portfolio can take larger style exposures, partly by chasing styles rewarded in training. We propose GovE2E (governed end-to-end), a dual-space governance framework that frees both choices while addressing both problems. A direction gate and allocation residual adjust each stock's tilt, an error budget constrains the signal's prediction error, and penalties constrain style exposure and active risk relative to equal weight. On the CSI 300 and S&P 500, GovE2E's out-of-sample Sharpe ratios significantly exceed those of equal weight and four existing methods across seeds. At a common intensity, learned directions outperform those predicted by a two-stage model in all four market-periods, significantly in three. The error budget brings the signal scale from several times that of realized returns to a comparable level; the penalties weaken style chasing and significantly raise the Sharpe ratio when added style exposure loses money.

</details>

### [Adverse Selection and Fill Timing in Limit Orders: A Dynamic Competing-Risks Framework](https://arxiv.org/abs/2612.12087)
*Chun Hin Cheung, Guanqiao Feng, Shravanth Srinivas et al.* · `q-fin.TR` · arXiv:2612.12087v1 · relevance 0.05

- **In one sentence**: A dynamic competing-risks survival framework jointly models when a passive limit order fills and whether that fill is adversely selected, comparing GRU, Transformer, GRU-Transformer, and Mamba sequence encoders on order book data.
- **In plain words**: When a trader leaves a buy or sell order waiting in the market, it can get filled at the worst moment, just before the price moves against it because someone better informed traded. This paper builds one model that predicts both when such an order will fill and whether that fill will turn out to be "toxic" (adversely selected). The authors test four different neural-network designs for reading the stream of order book updates.
- **Why it matters**: Limit orders are a core part of how electronic markets work, so better timing and toxicity signals bear on trading costs. The paper's main practical claim is that the linear-time Mamba encoder is a strong candidate for live use because it is fast at small batch sizes and cut toxic cost most in a backtest; the text does not show how this generalizes beyond its own setup.
- **Background needed**: - Limit order: an instruction to buy or sell at a set price that waits in the order book until someone trades against it.
- Adverse selection: the risk that a fill happens because a more informed trader knows the price is about to move against you.
- Markout horizon: how far ahead in time the price move is measured to judge whether a fill was toxic.
- Competing-risks survival model: a statistical method for predicting the time until one of several possible events happens, here fill versus other outcomes.
- Sequence encoder: a neural network that turns a history of market updates into a summary; GRU, Transformer and Mamba are different designs.
- Transformer cost grows with the square of sequence length (O(L²)), which makes frequent re-evaluation expensive; Mamba scales linearly. · level: research-level

<details><summary>Original abstract</summary>

Passive limit order execution exposes traders to adverse selection: informed counterparties fill orders just before unfavorable price moves. Prior work models fill timing or toxicity separately, and dominant Transformer-based approaches incur $O(L^{2})$ re-evaluation cost prohibitive for live order management. We present a dynamic competing-risks survival framework that jointly models when an order fills and whether the fill will be adversely selected, re-evaluating both as the limit order book updates. Within this framework, we compare four sequence encoders: GRU, Transformer, GRU-Transformer, and Mamba. All improve fill-timing discrimination substantially over an uninformed baseline, while toxicity detection proves horizon-dependent: gains are large at short markout horizons and vanish where a long horizon coincides with a scarce toxic class. No encoder leads on both objectives. The linear-time Mamba encoder is the strongest operational candidate: it is fastest at the small batch sizes characteristic of live order management, and in a passive-order backtest it delivers the largest reduction in toxic cost.

</details>

## Signal processing

### [Paradigm Shift of Cooperative ISAC: From Multi-band to Co-frequency Configuration](https://arxiv.org/abs/2612.12471)
*Yining Xu, Cunhua Pan, Jun Tang et al.* · `eess.SP` · arXiv:2612.12471v1 · relevance 0.12

- **In one sentence**: The paper compares two ways of running cooperative integrated sensing and communication (ISAC) across access points: giving each AP its own frequency band versus letting all APs share one band, and proposes a tensor-based method for the shared-band case that handles co-channel interference.
- **In plain words**: The paper looks at wireless base stations that both send data and sense their surroundings, such as detecting objects by how signals bounce back. One option gives each station its own slice of spectrum, which avoids interference but uses more spectrum as stations are added. The authors propose letting all stations share one frequency band and a signal-processing method that copes with the resulting interference, and they report that in simulations this achieves similar sensing accuracy with less spectrum and computation.
- **Why it matters**: Spectrum is scarce, and cooperative sensing is a candidate feature for future 6G networks, so reducing the bandwidth needed as more stations cooperate matters for that goal. The text reports only simulation results, so practical performance remains to be shown.
- **Background needed**: - ISAC: one radio system that both communicates and senses, e.g. estimating the range, speed, or direction of objects from reflected signals.
- Access point (AP): a wireless base station or transmitter/receiver node.
- Co-channel interference: unwanted signals from other nodes using the same frequency at the same time.
- Tensor: a multi-dimensional array of numbers; tensor decomposition splits such data into simpler structured parts.
- Data association and information fusion: matching detections seen by different APs to the same object and combining them.
- Spectrum usage / bandwidth: the width of frequency range a system occupies. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates two cooperative integrated sensing and communication (ISAC) paradigms: multi-band coop- erative ISAC and co-frequency cooperative ISAC. In the multi- band paradigm, each access point (AP) is assigned a dedicated frequency band to eliminate co-channel interference. A tensor- decomposition-based method is first introduced to estimate sens- ing parameters locally at each AP, followed by information fusion for cooperative sensing. Although this setup is straightforward to implement, assigning orthogonal frequency bands to different APs causes the total sensing bandwidth to increase linearly with the number of cooperating APs, which limits its scalability in spectrum-constrained 6G networks. To address this limitation, we advocate a co-frequency configuration, where all APs share the same frequency band. In this paradigm, we propose a signal processing method for co-frequency cooperative ISAC. Specifi- cally, the received signal containing co-frequency interference is formulated as a tensor. Then, we exploit the special structure of the received signal tensors across different APs. Based on this structure, we design a tensor-based signal processing algorithm for single-AP parameter estimation which circumvents the impact of co-frequency interference, and then design a co-frequency data association and information fusion method to achieve coopera- tive sensing. Simulation results demonstrate that the proposed co-frequency paradigm achieves comparable sensing accuracy and robustness with lower spectrum usage and computational overhead than the multi-band paradigm.

</details>

### [ISAC Beampattern Design and Performance Tradeoffs Under Different Propagation Conditions](https://arxiv.org/abs/2612.13473)
*Kenan Turbic, Berkan Kilic, Slawomir Stanczak* · `eess.SP` · arXiv:2612.13473v1 · relevance 0.12

- **In one sentence**: The paper uses a matrix nearness approach to design transmit covariance matrices for integrated sensing and communication (ISAC) that approximate a desired sensing beampattern under communication constraints, and examines the resulting sensing-communication and inter-path power tradeoffs for LoS and NLoS channels with distributed or concentrated scattering.
- **In plain words**: This paper looks at how a base station with many antennas should aim its radio power so that it can both talk to a user and sense objects, such as detecting reflections from the environment. The authors shape the spread of transmitted power to match a target pattern while keeping communication working. They then compare how this plays out when the user has a direct line of sight versus when signals bounce off scattered surfaces.
- **Why it matters**: Sharing one set of radio signals for communication and sensing is a central idea for future wireless networks, so how power gets split between the two is a practical design question. The text describes the tradeoffs qualitatively; it does not give the specific numbers or how strong the effects are, so the scope of the findings is unclear from this summary alone.
- **Background needed**: - Multi-antenna arrays: several antennas can steer radio energy into chosen directions, called beamforming.
- Beampattern: a map of how much transmitted power goes in each direction.
- ISAC: a single system that both communicates and senses (like radar) using the same signals.
- Transmit covariance matrix: a mathematical object describing how power and signal patterns are distributed across the antennas.
- Line-of-sight (LoS) vs non-LoS: whether a direct, unobstructed path exists between transmitter and user, or the signal must arrive via reflections and scattering.
- Matrix nearness: choosing a matrix that is as close as possible to a target matrix under given constraints. · level: research-level

<details><summary>Original abstract</summary>

Beampattern design for optimal spatial power distribution and efficient receiver-side processing is one of the key aspects of array processing in multi-antenna communication, radar, and emerging integrated sensing and communication (ISAC) systems. This paper considers ISAC beamforming design based on a matrix nearness approach, optimizing the transmit covariance matrix to approximate a desired sensing beampattern while satisfying communication constraints. We investigate the resulting beamforming characteristics and sensing-communication tradeoffs under different user propagation conditions, including line-of-sight (LoS) and non-LoS scenarios with distributed and concentrated scattering. The results reveal the underlying power tradeoff between sensing and communication, as well as between different propagation paths.

</details>

## Audio and speech

### [Listen, Look Up, Learn: Towards Recursively Self-Improving Automatic Speech Recognition](https://arxiv.org/abs/2612.12673)
*Donghang Wu, Yizhou Peng, Aulia Adila et al.* · `eess.AS` · arXiv:2612.12673v1 · relevance 0.17

- **In one sentence**: RSI-ASR proposes an iterative self-training loop in which a speech recognizer re-decodes unlabelled audio with domain-dictionary candidates, keeps high-confidence corrections as pseudo-labels, masks unresolved words in the training loss, and repeats the process over rounds.
- **In plain words**: Speech recognition software often mishears words, especially specialized terms in fields like medicine or law. This paper asks whether a recognizer can improve itself using only raw, unlabelled recordings, without help from other AI systems or human-written transcripts. The method checks its own uncertain words against a list of domain terms, keeps the corrections it is confident about, ignores the rest during training, and then repeats the cycle.
- **Why it matters**: Most ways of improving a recognizer for a new domain need either labelled data or extra models to filter errors, which are costly. The text reports consistent gains across four models and two domains, but the summary gives no details on the datasets, the size of the gains beyond the stated range, or how well the approach holds up over many rounds, so its wider significance is unclear.
- **Background needed**: - Automatic speech recognition (ASR): software that converts spoken audio into text.
- Word error rate (WER): the share of words transcribed wrongly; a lower number is better. A "percentage point" is the difference between two such rates.
- Pseudo-label: a transcript produced by the model itself, treated as if it were correct for training.
- Self-training / recursive self-improvement: a model learns from its own outputs, and the process is repeated so each round builds on the last.
- Domain dictionary: a list of specialized words used to suggest likely corrections.
- Masking in the training loss: telling the training process to skip uncertain words so they do not teach wrong answers.
- Decoding: the step where a model turns audio into its most likely word sequence. · level: research-level

<details><summary>Original abstract</summary>

An ideal speech recognizer should get better at listening by listening in the domain it serves. The key is to independently detect its own errors and learn to avoid repeating them in future transcriptions. To this end, we introduce RSI-ASR to investigate whether an automatic speech recognition (ASR) model can achieve recursive self-improvement (RSI) from unlabelled speech without relying on external models for data filtering or training supervision. Specifically, RSI-ASR builds on the ability of an ASR model to recover words it initially misrecognized when given plausible alternatives. With candidates from a domain dictionary, the model re-decodes the original audio, replaces uncertain words with high-confidence corrections, and masks unresolved words in the training loss. The model trained on these refined pseudo-labels then detects and corrects errors in the next round. Experimental results show that RSI-ASR consistently improves recognition across four ASR models and two distinct domains. Without dictionary assistance at inference time, RSI-ASR reduces word error rate by 3.61--10.24 percentage points compared with the original models using dictionary-assisted decoding.

</details>

### [Towards Scalable Speech Quality Assessment with Natural Language Reasoning and Descriptions](https://arxiv.org/abs/2612.12166)
*Yijie Li, Xinyu Liang, Pol Grau Jurado et al.* · `eess.AS` · arXiv:2612.12166v1 · relevance 0.14

- **In one sentence**: The paper proposes an automated pipeline that builds a large synthetic, multilingual speech quality dataset (AutoSQA-1k) with pseudo-labels from pretrained models and LLM-written descriptions, then fine-tunes an audio language model on it and reports gains in Pearson correlation on six unseen human-rated datasets.
- **In plain words**: Judging how good a recording of speech sounds usually requires people to listen and rate it, which is slow and expensive. This paper builds a large collection of speech clips automatically: it adds controlled distortions such as noise, uses existing rating models to label them, and has a language model write plain-language descriptions of the problems. Training an audio AI model on this automatically built data improved how well its scores matched human ratings on six other datasets it had not seen.
- **Why it matters**: Speech quality checks matter for calls, streaming, and speech technology, and describing the problem in words (not just a number) can help people act on it. The text suggests the approach could make such assessment cheaper to scale, but it does not show how well it works beyond the reported test sets.
- **Background needed**: - Speech quality assessment (SQA): automatically predicting how good speech sounds, usually matching average human ratings.
- Pearson correlation coefficient (PCC): a score from -1 to 1 measuring how closely predictions track human ratings; higher is better.
- Audio language model: an AI model that takes sound as input and produces text output.
- Pseudo-labels: labels produced by a model rather than by people; they can be noisy.
- Synthetic degradation: deliberately adding noise or distortion to clean speech so the true problem is known.
- Fine-tuning: further training an existing model on a specific dataset.
- QualiSpeech: a human-annotated speech quality dataset used here as the comparison baseline. · level: research-level

<details><summary>Original abstract</summary>

Descriptive speech quality assessment (SQA) bridges numerical ratings with natural-language reasoning but is severely constrained by the cost of human annotation. To overcome this scalability limit, we introduce an automated dataset construction framework, leveraging controlled synthetic degradations, multi-dimensional pseudo-labeling via pretrained SQA models, and LLM-driven text generation. Using this framework, we create AutoSQA-1k, a 1,000-hour multilingual dataset comprising 246k speech clips. We validate this dataset by fine-tuning a large audio language model and compare it against the human-annotated QualiSpeech baseline. Results show that training on AutoSQA-1k yields absolute Pearson correlation coefficient (PCC) gains of 0.055 to 0.312 across six unseen human-rated datasets. Further, our experiments suggest improvement in noise and distortion detection, as well as interval of occurrence.

</details>

## Control systems

### [Economic Nonlinear Model Predictive Control for Vertical-Axis Wind Turbines Across Full Wind Speed Envelope](https://arxiv.org/abs/2612.12345)
*Tri Ngo, Dan Bouzolin, D. Todd Griffith et al.* · `eess.SY` · arXiv:2612.12345v1 · relevance 0.18

- **In one sentence**: The paper proposes an economic nonlinear model predictive control (ENMPC) scheme that uses only generator torque to maximize energy capture of a vertical-axis wind turbine across the full range of wind speeds, while enforcing rotor-speed and structural load constraints, and evaluates it in the coupled OWENS aerodynamic-structural simulator with OLAF aerodynamics.
- **In plain words**: Wind turbines need to be controlled differently in light, moderate, and strong winds, and most controllers switch between separate rules at set wind speeds. This paper describes a single control method that adjusts the turbine's generator resistance at all wind speeds, aiming to produce as much energy as possible while keeping forces and moments on the structure within limits. The method was tested in a detailed computer simulation under wind conditions defined by international standards, and the authors report consistent power maximization and constraint satisfaction within acceptable tolerances.
- **Why it matters**: Avoiding switching between control modes could make turbine operation smoother and simpler to design, and limiting structural loads matters for long equipment life, especially for offshore installations. The text reports only simulation results, so how well the approach carries over to real turbines is not established here.
- **Background needed**: - Vertical-axis wind turbine (VAWT): a turbine whose rotor spins around a vertical shaft, unlike the common propeller-style design.
- Model predictive control (MPC): a control method that repeatedly solves an optimization over a short future window, using a mathematical model of the system, and applies the first step of the result.
- Economic MPC: a variant that optimizes a real-world objective such as energy revenue rather than just tracking a set target.
- Nonlinear: the system's behavior does not scale in a simple proportional way, so the model is more complex.
- Generator torque: the resisting turning force the generator applies to the rotor, which is the control input here.
- Constraints: limits on rotor speed, thrust, side-to-side force, and overturning moment that the controller must respect.
- Turbulence intensity: a measure of how gusty the wind is; IEC standards define typical values for design testing.
- OWENS and OLAF: a coupled offshore wind simulation tool and a vortex-filament aerodynamics model used to compute airflow around the blades. · level: research-level

<details><summary>Original abstract</summary>

This paper presents an Economic Nonlinear Model Predictive Control (ENMPC) framework to maximize the energy production of vertical-axis wind turbines (VAWTs). The formulation explicitly accounts for power losses and enforces constraints on rotor speed, thrust force, side-to-side force, and overturning moment. Unlike conventional controllers that rely on switching logic as a function of wind speed, the proposed ENMPC achieves seamless operation throughout the wind speed envelope using a single, unified formulation with generator-torque- only actuation. Control performance is evaluated within the high-fidelity Offshore Wind/Water ENergy Simulator (OWENS), with fully coupled aerodynamic and structural degrees of freedom enabled. OWENS uses the cOnvecting LAgrangian Filaments (OLAF) aerodynamics model. The results demonstrate consistent power maximization and robust constraint satisfaction, within acceptable tolerances, across a wide range of wind conditions with turbulence intensities prescribed according to International Electrotechnical Commission (IEC) standards.

</details>

### [Distributed Control Barrier Functions with Feasibility-Preserving Adaptive Allocation](https://arxiv.org/abs/2612.13203)
*Ming Li, Nicola De Carli, Dimos V. Dimarogonas* · `eess.SY` · arXiv:2612.13203v1 · relevance 0.18

- **In one sentence**: The paper proposes a distributed allocation scheme for CBF-based QPs in multi-agent systems that negotiates coupling-constraint shares via a log-barrier on local feasibility margins, so each agent's local QP stays strictly feasible during the negotiation.
- **In plain words**: Several robots must each obey safety rules that involve more than one robot at once, and each robot can only solve its own small optimization problem. This paper studies how to split those shared safety requirements between the robots so that each robot's local problem stays solvable while the group converges toward the best overall solution. The authors report that, for a frozen state, starting from a strictly feasible split keeps every local problem strictly feasible, and the result lands within a tunable gap of the centralized optimum.
- **Why it matters**: Safe multi-robot control depends on keeping every local controller solvable, and prior negotiation methods assumed this without guarantee. The paper claims a guarantee of continuous-time safety along closed-loop trajectories under a uniform strict feasibility condition, and demonstrates it on a multi-robot reach-avoid task. Its practical reach beyond that single demonstration is not established in the text.
- **Background needed**: - Control barrier function (CBF): a function whose sign-based condition certifies that a system stays in a safe set.
- Quadratic program (QP): an optimization problem with a quadratic cost and linear constraints, solved at each control step to pick a safe input.
- Multi-agent / distributed control: several agents each solve part of a shared problem using only local information and limited communication.
- Coupling constraint: a safety condition involving more than one agent, which must be divided among them.
- Feasibility: whether a problem has at least one solution satisfying all its constraints; "strictly feasible" means a solution exists with some slack.
- Logarithmic barrier: a penalty term that grows without bound as a quantity approaches zero, keeping iterates away from the boundary of the feasible region.
- Centralized optimum: the best solution if one controller could see and solve everything at once. · level: research-level

<details><summary>Original abstract</summary>

Distributed implementations of control barrier function (CBF)-based quadratic programs (QPs) for multi-agent systems allocate each coupling constraint among the agents involved. Every agent then enforces its own share through a local QP. Recent methods negotiate this allocation online to converge to the centralized optimum. However, they assume that every local QP is feasible for every allocation, which is not guaranteed even when the centralized QP is feasible. In this paper, we propose a feasibility-preserving distributed allocation approach to address this issue. Specifically, we quantify local feasibility through a feasibility margin computed by each agent via a local convex program, and incorporate these margins into the negotiation through a logarithmic barrier. We show that, for a frozen state, when initialized at a strictly feasible allocation, the resulting flow keeps every local QP strictly feasible and converges to within a tunable gap of the centralized optimum. Moreover, along closed-loop trajectories, the continuous-time flow preserves strict feasibility, and hence safety at all times, for every positive gain under uniform strict feasibility of the centralized QP. Finally, the effectiveness of the approach is demonstrated through a multi-robot reach-avoid task with pairwise and collective constraints.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 48 | 48 | 2 |
| Differential geometry | 40 | 40 | 2 |
| Partial differential equations | 51 | 51 | 2 |
| Harmonic analysis | 47 | 47 | 2 |
| Complex analysis | 18 | 18 | 2 |
| Operator algebras and spectral theory | 19 | 19 | 2 |
| Algebra | 33 | 33 | 2 |
| Representation theory | 23 | 23 | 2 |
| Number theory | 30 | 30 | 2 |
| Algebraic geometry | 40 | 40 | 2 |
| Topology | 19 | 19 | 2 |
| Dynamical systems | 23 | 23 | 2 |
| Combinatorics | 75 | 75 | 2 |
| Numerical analysis | 31 | 31 | 2 |
| Logic and foundations | 12 | 12 | 2 |
| Mathematical physics | 46 | 46 | 2 |
| Optimization and control | 49 | 49 | 2 |
| Statistics theory | 26 | 26 | 2 |
| Statistical methods and applications | 43 | 43 | 2 |
| AI industry news | 39 | 36 | 5 |
| Model architectures and training | 86 | 86 | 2 |
| Machine learning theory | 15 | 15 | 2 |
| Large language models | 81 | 81 | 2 |
| Computer vision | 192 | 192 | 2 |
| Reinforcement learning | 33 | 33 | 2 |
| AI safety and alignment | 42 | 42 | 2 |
| Interpretability | 10 | 10 | 2 |
| AI for mathematics | 14 | 14 | 2 |
| Robotics and embodied AI | 126 | 126 | 2 |
| Security and cryptography | 47 | 47 | 2 |
| Algorithms and complexity | 46 | 46 | 2 |
| Programming languages and formal methods | 32 | 32 | 2 |
| Systems and networking | 37 | 37 | 2 |
| Human-computer interaction | 21 | 21 | 2 |
| Information theory | 21 | 21 | 2 |
| High-energy theory and gravity | 92 | 92 | 2 |
| Statistical physics | 36 | 36 | 2 |
| Condensed matter | 59 | 59 | 2 |
| Particle physics | 67 | 67 | 2 |
| Nuclear physics | 20 | 20 | 2 |
| Quantum information and computing | 107 | 107 | 2 |
| Optics and atomic physics | 27 | 27 | 2 |
| Fluids and plasma | 29 | 29 | 2 |
| Biological physics | 7 | 7 | 2 |
| Climate, atmosphere and Earth | 7 | 7 | 2 |
| Cosmology | 33 | 33 | 2 |
| Galaxies | 52 | 52 | 2 |
| Exoplanets and planetary science | 17 | 17 | 2 |
| High-energy astrophysics | 36 | 36 | 2 |
| Stars and the Sun | 42 | 42 | 2 |
| Chemical physics | 15 | 15 | 2 |
| Materials science | 55 | 55 | 2 |
| Soft matter and polymers | 19 | 19 | 2 |
| AI for chemistry and materials | 25 | 25 | 2 |
| Biochemistry | 22 | 19 | 2 |
| Pharmacology and drug discovery | 16 | 13 | 2 |
| Computational and systems biology | 133 | 130 | 2 |
| Neuroscience | 119 | 115 | 2 |
| Genetics and genomics | 53 | 50 | 2 |
| Cell and molecular biology | 64 | 60 | 2 |
| Immunology and microbiology | 97 | 93 | 2 |
| Cancer biology | 28 | 23 | 2 |
| Ecology and evolution | 51 | 47 | 2 |
| Plant biology | 20 | 17 | 2 |
| Bioengineering and synthetic biology | 29 | 26 | 2 |
| Mathematical biology (arXiv) | 18 | 18 | 2 |
| Epidemiology | 23 | 18 | 2 |
| Infectious diseases | 11 | 7 | 2 |
| Public and global health | 19 | 15 | 2 |
| Psychiatry and neurology | 30 | 26 | 2 |
| Oncology | 6 | 3 | 1 |
| Health informatics and medical AI | 14 | 9 | 2 |
| Econometrics and applied economics | 7 | 7 | 2 |
| Economic theory | 6 | 6 | 2 |
| Game theory and algorithmic economics | 14 | 14 | 2 |
| Mathematical finance | 4 | 4 | 2 |
| Financial markets | 10 | 10 | 2 |
| Signal processing | 31 | 31 | 2 |
| Audio and speech | 23 | 23 | 2 |
| Control systems | 39 | 39 | 2 |

<!-- {% endraw %} -->
