# Research digest · 2026-12-14
<!-- {% raw %} -->

New papers posted from about 2026-12-13 to 2026-12-14 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Leveraging Canopy Position to Reveal Regulators of Photosynthesis in Energy Sorghum](https://www.biorxiv.org/content/10.64898/2026.12.10.772986v1)** (Computational and systems biology): Energy sorghum is a tall crop grown for biofuel, and its yield depends on how well its leaves turn sunlight into sugar. This study sampled leaves at different heights in the plant canopy and from shaded and sunlit rows to see how light and leaf age affect photosynthesis and which genes are switched on or off. The authors used these measurements to map a network of genes and to flag some regulatory genes that may control photosynthesis, then tested a few of them in lab assays and mutant plants.
- **[Additive Combinatorics and Quantum Information Theory](https://arxiv.org/abs/2612.18993)** (Quantum information and computing): This is a review paper about how two mathematical fields, one studying quantum computers and information and the other studying patterns in sets of numbers and how they add up, have increasingly borrowed ideas from each other. It describes the connections rather than reporting one new experiment. The text provided is only the abstract, so it does not give the specific results or methods covered in detail.
- **[Mapping Stem Cell Extracellular Vesicle Recipients Reveals Age-Dependent Retargeting](https://www.biorxiv.org/content/10.64898/2026.12.10.772984v1)** (Cell and molecular biology): Muscle stem cells send tiny packets of molecular messages, called extracellular vesicles, to nearby cells. This paper asks whether muscle aging weakens that messaging because the stem cells make fewer packets, or because the packets end up going to the wrong cells. The authors built a method that corrects for how common each cell type is, and found that aged muscle still makes the packets but sends them mostly to immune cells such as monocytes and macrophages.

## Probability

### [Matrix approximation of free stochastic differential equations](https://arxiv.org/abs/2612.18397)
*Jiaxin Wei, Zhi Yin* · `math.PR` · arXiv:2612.18397v1 · relevance 0.27

- **In one sentence**: The paper proves that large random Hermitian matrices driven by stochastic differential equations, with locally Lipschitz coefficients applied via functional calculus, have spectral distributions and normalized traces that converge to those of the corresponding free stochastic differential equation as matrix size grows.
- **In plain words**: The paper studies randomly evolving grids of numbers (matrices) whose size grows, and asks whether their behavior settles into a predictable limit. It shows that the distribution of their eigenvalues (the "spectrum") converges to the distribution given by a related equation from free probability, a framework for noncommuting random variables. Under extra smoothness conditions and a well-behaved starting matrix, it also gets almost-sure convergence of normalized traces and operator norms, uniformly over finitely many observation times in a fixed interval.
- **Why it matters**: It connects random matrix theory and free probability through stochastic dynamics, a natural bridge for researchers in both areas. The text does not indicate specific applications, so the broader significance is unclear from this abstract alone.
- **Background needed**: - Hermitian matrix: a square grid of complex numbers equal to its own conjugate transpose; its eigenvalues are real.
- Stochastic differential equation (SDE): an equation describing how a quantity evolves with a deterministic drift plus random noise (Brownian motion).
- Empirical spectral measure: the distribution of a matrix's eigenvalues, viewed as a probability distribution.
- Functional calculus: applying a function to a matrix via its eigenvalues.
- Free probability: a probability theory for noncommutative (matrix-like) random variables, with its own notion of independence.
- Weak convergence, almost-sure convergence, and operator norm: standard senses in which random sequences and matrices approach limits.
- Locally Lipschitz: functions that are not too steep on bounded regions. · level: research-level

<details><summary>Original abstract</summary>

We consider Hermitian matrix-valued stochastic differential equations and their free counterparts with locally Lipschitz real coefficient functions applied by functional calculus. The drift satisfies the condition $u\alpha(u)\le c_\alpha(1+u^2)$ for some $c_\alpha\ge0,$ and the square of the diffusion kernel has quadratic growth. We prove that the empirical spectral measure of the matrix-valued equation converges weakly to that of the corresponding free equation. Moreover, under local operator Lipschitz regularity and strongly convergent deterministic initial matrix, we prove almost-sure convergence of normalized polynomial traces and operator norms, uniformly over finite collections of observation times in a compact interval.

</details>

### [Matrix-Product Factorization of Random Graphs](https://arxiv.org/abs/2612.17585)
*Mohammad Parsa Elahimanesh* · `math.CO` · arXiv:2612.17585v1 · relevance 0.25

- **In one sentence**: For fixed p in (0,1), the adjacency matrix of G(n,p) is asymptotically almost surely not a product of two simple-graph adjacency matrices; the proof goes via a degree-multiplicity argument under spread and no-large-balanced-bipartite-subgraph assumptions, finished with Bollobás's theorem on the uniqueness of the maximum degree.
- **In plain words**: The paper asks whether a random network, built by including each possible link independently with probability p, can be written as the "matrix product" of two other networks' connection tables. It shows that, with high probability as the network grows, it cannot. The argument works by showing that a factorable graph would need every vertex degree (number of links at a node) to appear at least twice, which a random graph almost never satisfies.
- **Why it matters**: This is a clean probabilistic statement about when a structured algebraic decomposition of a graph exists, and it is a case where a classical degree result does the decisive work. The text does not say how it connects to wider applications, so any broader significance is unclear from the abstract alone.
- **Background needed**: - Adjacency matrix: a grid of 0s and 1s recording which pairs of vertices are linked.
- Simple graph: a network with no loops and no repeated links.
- Matrix product of graphs: multiplying two adjacency matrices (in the usual sense) to get a third; "factorable" means the target graph arises this way.
- Random graph G(n,p): n vertices, each pair linked independently with probability p.
- "Asymptotically almost surely": with probability tending to 1 as n grows.
- Vertex degree: the number of links at a vertex.
- Bollobás's theorem: a classical result about when the maximum degree in a random graph is attained by a unique vertex. · level: research-level

<details><summary>Original abstract</summary>

For every fixed $0<p<1$, the adjacency matrix of the random graph $G(n,p)$ is asymptotically almost surely not a product of two adjacency matrices of simple graphs. We prove that, under a bound on the spread of the degrees and in the absence of a large balanced complete bipartite subgraph, factorability forces every vertex degree to occur at least twice. A classical theorem of Bollob\'as on the uniqueness of the maximum degree then gives the result.

</details>

## Differential geometry

### [Surfaces with Constant Principal Curvatures in Three-Dimensional Metric Lie Groups](https://arxiv.org/abs/2612.18890)
*Tarcios Andrey Ferreira, Fernando Manfio, Jo\~ao Paulo dos Santos* · `math.DG` · arXiv:2612.18890v1 · relevance 0.26

- **In one sentence**: The paper classifies surfaces with constant principal curvatures in three-dimensional metric Lie groups, separately for unimodular and non-unimodular groups, and shows these surfaces are homogeneous.
- **In plain words**: The paper studies curved surfaces sitting inside a family of three-dimensional spaces that have symmetry built into their geometry. The authors sort out exactly which surfaces have a constant "bend" in their two main curving directions. They report that these surfaces turn out to be the ones that look the same everywhere, and that in one class of spaces they are all flat-bent in a balanced way, while the other class allows some that are not.
- **Why it matters**: This is a focused classification result in differential geometry, extending known work on constant-curvature surfaces from simpler spaces to Lie groups. The text is only the abstract, so the broader significance and the methods are not visible here.
- **Background needed**: - Lie group: a smooth space that is also a group, such as rotations or translations, whose geometry is the same around every point.
- Metric Lie group: a Lie group with a way of measuring distances and angles that is consistent with the group structure.
- Unimodular: a property of the group's invariant measure; roughly, the group does not drift when you translate volumes around.
- Principal curvatures: the maximum and minimum amounts a surface bends at a point, taken along perpendicular directions.
- Minimal surface: a surface whose average bending is zero everywhere, like a soap film.
- Homogeneous surface: one whose symmetries move any point to any other point. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we classify surfaces with constant principal curvatures in tridimensional metric Lie groups, which can be distinguished between being unimodular and non-unimodular, showing that these surfaces are precisely the homogeneous surfaces. Moreover, in the unimodular case, such surfaces are always minimal, while in the non-unimodular case there are non-minimal examples.

</details>

### [Para-Hermitian geometry on the Lie group of the real hyperbolic space](https://arxiv.org/abs/2612.17768)
*Yamile Godoy, Silvio Reggiani* · `math.DG` · arXiv:2612.17768v1 · relevance 0.22

- **In one sentence**: The paper classifies left-invariant para-Hermitian structures on the simply connected solvable Lie group that acts simply transitively on real hyperbolic space of dimension 2n, shows they fall in Gadea-Masqué class W4 ⊕ W8 and are conformally flat para-Kähler, and integrates the associated para-magnetic flows.
- **In plain words**: This paper studies a particular symmetric geometric space, a Lie group (a smooth space whose points can be multiplied, like a continuous family of symmetries), and the special geometric structures that can be placed on it. The author(s) sort these structures into families up to a natural notion of sameness, and find that all of them are essentially the same as a flat, simple geometry on an open region of a space with n "positive" and n "negative" directions. They also use this to solve the equations of motion for certain magnetic-type flows and describe how those flows behave globally.
- **Why it matters**: The work gives a complete classification in a specific, well-defined setting, and it links a structural classification to explicitly solvable dynamics. Its broader significance is probably limited to the para-complex and pseudo-Riemannian geometry community; the text does not indicate wider applications.
- **Background needed**: - Lie group: a smooth space with a compatible group multiplication, used to model continuous symmetries.
- Left-invariant structure: a geometric object that stays unchanged when the group acts on it from the left.
- Real hyperbolic space: a curved space of constant negative curvature; here of dimension 2n.
- Para-Hermitian / para-Kähler geometry: a "split" cousin of complex geometry in which the square of the structure map is the identity rather than minus the identity, giving signature (n,n).
- Pseudo-Riemannian metric: a way of measuring lengths and angles that can be positive in some directions and negative in others.
- Gadea-Masqué classification: a standard scheme that sorts almost-para-Hermitian structures into classes W1 to W8 by their covariant derivative properties.
- Conformally equivalent: the two geometries differ only by a positive rescaling of lengths at each point, which preserves angles.
- Magnetic flow: the motion of a particle on a space under a magnetic field, described by a geodesic-type equation with an extra force term. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be the simply connected solvable Lie group acting simply transitively on the real hyperbolic space of dimension $2n$. In this article, we give the classification of left-invariant para-Hermitian structures on $G$ up to para-holomorphic equivalence. We prove that all these structures belong to Gadea-Masqu\'e class $\mathcal W_4 \oplus \mathcal W_8$ and are conformally equivalent to the flat para-K\"ahler metric on an open set of $\mathbb R^{n,n}$. As an application, we explicitly integrate the associated para-magnetic flows and study their global dynamics.

</details>

## Partial differential equations

### [Global well-posedness of classical solutions to the vacuum free boundary problem of the 3D degenerate compressible Navier-Stokes equations](https://arxiv.org/abs/2612.18132)
*Jiawen Zhang, Liang Zhao, Shengguo Zhu* · `math.AP` · arXiv:2612.18132v1 · relevance 0.18

- **In one sentence**: Establishes global-in-time classical well-posedness for the 3D barotropic compressible Navier-Stokes equations with density-dependent viscosity (proportional to rho^delta, delta>1) in a vacuum free boundary setting, starting from small data near Sideris' expanding affine ideal-fluid motions, with uniform-in-viscosity estimates and convergence to the compressible Euler equations.</one_liner>
<parameter name="plain">The paper studies how a gas-like fluid in three dimensions behaves when it spreads out and its edge borders empty space (a vacuum), with the boundary itself moving. Starting from a small initial density and a velocity close to a known expanding pattern, the authors prove that smooth solutions exist for all time. They also show that the velocity cannot fade to zero over time, unlike the constant-viscosity case, and that the solutions converge to those of the simpler inviscid Euler model for arbitrarily long times.
- **Why it matters**: Vacuum boundaries are hard because the equations lose their usual smoothing structure there, so results that control regularity up to a moving edge are technically delicate. The text suggests the result matters for the mathematical theory of compressible fluids and for justifying the Euler approximation, but the text does not say how it bears on applications.
- **Background needed**: - Compressible Navier-Stokes equations: PDEs describing viscous fluids whose density can change, such as gases.
- Vacuum free boundary: the interface where fluid density drops to zero and the fluid edge moves with the flow.
- Density-dependent viscosity (rho^delta): internal friction that depends on density, which vanishes at the vacuum edge and makes the equations degenerate there.
- Well-posedness: existence, uniqueness and continuous dependence on initial data; global means for all time.
- Classical/smooth solutions and Sobolev spaces H^s: functions with s derivatives in an L2 sense, used to measure regularity.
- Compressible Euler equations: the inviscid limit of the same fluid model, with no friction.
- Sideris' expanding compactly supported affine motions: explicit ideal-fluid solutions whose support expands, used as a reference profile. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we establish the global-in-time well-posedness of classical solutions to the vacuum free boundary problem for the three-dimensional barotropic compressible Navier-Stokes equations with density-dependent viscosities proportional to $\rho^\delta$ ($\delta>1$). The initial density $\rho_0$ is sufficiently small, and the initial velocity $u_0$ is close to a velocity field generated by the expanding compactly supported affine motions of ideal fluids constructed by Sideris (Arch Rational Mech Anal 225:141-176, 2017). The momentum equations degenerate in both time evolution and spatial dissipation at the fluid-vacuum interface, making the propagation of velocity regularity near the vacuum particularly challenging. By analyzing the intrinsic singular structure of this degenerate system, we identify one class of admissible initial density profiles and establish global well-posedness for the local sound speed $\rho_0^{(\gamma-1)/2}\in H^s$, with integer $s\geq 3$, allowing discontinuities in its first-order derivatives across the moving boundary. For $s\geq 4$, the solutions are smooth up to the moving boundary. Moreover, in contrast to the constant-viscosity theory, we show that no global regular solution can have its velocity $L^\infty$ norm decay to zero as time tends to infinity. Finally, the global-in-time energy estimates are uniform with respect to the viscosity coefficients, yielding strong convergence of classical solutions of the degenerate compressible Navier-Stokes equations to those of the compressible Euler equations in $H^s$ (for any integer $s\geq 3$) for arbitrarily large time.

</details>

### [Diffusion--wave asymptotics and optimal decay rates of solutions to the damped compressible Euler system in $\RR^3$](https://arxiv.org/abs/2612.18065)
*Xiongfeng Yang, Zhen Yang* · `math.AP` · arXiv:2612.18065v1 · relevance 0.12

- **In one sentence**: Establishes diffusion-wave asymptotics, an asymptotic profile, and optimal L^p time-decay rates for small perturbations of the 3D compressible Euler system with linear damping around a nonzero constant state, split by whether the perturbation's mass is zero or nonzero.
- **In plain words**: This paper studies how small disturbances in a compressible gas (air-like fluid) settle down over time when the flow is slowed by a damping force, in three-dimensional space. The authors build the basic response to a localized disturbance, compare the full solution with a simpler approximate shape that captures its long-run behavior, and measure how fast the difference fades. They then state how fast the disturbance decays, with the rate depending on whether the total amount of the disturbed quantity is zero or not.
- **Why it matters**: Decay rates and long-time profiles tell us how quickly damped fluid systems return to equilibrium, which matters for the mathematical theory of gas and wave dynamics. The text does not indicate applications or connections beyond this theory, so its wider significance is unclear from the summary alone.
- **Background needed**: - Compressible Euler system: equations describing the motion of a gas where density, velocity and pressure change, with no viscosity.
- Linear damping: a friction-like term that slows the flow in proportion to its velocity.
- Small perturbation around a constant equilibrium: the question is how a small deviation from a uniform, resting-like state evolves.
- Damped wave equation and diffusion-wave behavior: with damping, waves become diffusion-like at late times, spreading out and smoothing.
- Helmholtz decomposition: splitting a vector field into a part with no curl and a part with no divergence, to handle each separately.
- Sobolev norms and L^p spaces: standard ways of measuring the size and smoothness of a function.
- Optimal decay rate: the best possible power-law speed at which the disturbance shrinks over time. · level: research-level

<details><summary>Original abstract</summary>

The present work investigates the diffusion-wave asymptotics and optimal time-decay rates for regular small perturbations of the three-dimensional compressible Euler system with linear damping around a non-zero constant equilibrium. The fundamental solution of the linearized damped Euler system is established via the explicit representation of the associated damped wave equation and Helmholtz decomposition. Global time decay of the perturbation in Sobolev norms is derived by coupling bounds on its lower-order spatial derivatives with higher-order energy estimates. An asymptotic profile is constructed from that of the linear damped wave structure, and the time decay of the deviation between the full perturbation and this profile is obtained in $L^p$ for all $1<p<\infty$. Optimal decay rates are finally classified according to whether the perturbation mass is nonzero or zero.

</details>

## Harmonic analysis

### [Sharp $L^p$ bounds for $k$-parameter spherical maximal function](https://arxiv.org/abs/2612.18176)
*Aswin Govindan Sheri, K. Jotsaroop, Joydwip Singh* · `math.CA` · arXiv:2612.18176v1 · relevance 0.28

- **In one sentence**: The paper proves sharp L^p bounds for a k-parameter spherical maximal operator on R^n, with anisotropic (direction-dependent) dilations, extending the strong (k=n) and Stein (k=1) spherical maximal functions, using a TT* argument adapted from prior work, and gives a sharp counterexample showing the range of p is necessary.</one_liner>
<parameter name="plain">The paper studies a averaging operator: it takes a function, averages it over spheres whose sizes can be stretched by different amounts in different directions, and keeps the largest average over all such sizes. It shows that the range of input sizes p for which this maximal average stays controlled is exactly right, meaning it cannot be enlarged, and it builds an example that confirms this limit.
- **Why it matters**: Maximal averages over spheres are a central tool in analysis, and the strong and Stein versions are classical special cases of this family. The text does not say what wider applications it has, so its broader importance is unclear from this text alone.
- **Background needed**: - Maximal function: the supremum over a family of averages of a function, used to control how a function behaves locally.
- L^p spaces: measure how large a function is using a power p; "L^p bound" means the operator maps L^p-functions to L^p-functions with a controlled constant.
- Spherical average: the mean value of a function over a sphere centred at a point, with a given radius.
- Anisotropic dilation: stretching space by different factors along different coordinate directions.
- TT* argument: a standard functional-analysis trick that bounds an operator by studying its adjoint composed with itself.
- Sharpness: showing a range of exponents cannot be improved, usually by a counterexample. · level: research-level

<details><summary>Original abstract</summary>

Define the $k$-parameter $(1\leq k \leq n)$ spherical maximal function on $\mathbb{R}^n$ by $${M}_{k,n}f(x)=\sup_{\boldsymbol{r}\in(0,\infty)^k}|f\ast\sigma_{\boldsymbol{r}}(x)|,$$ using the anisotropic dilation $\delta_{\boldsymbol{r}}(u_1,\dots, u_n) := (r_1u_1,\dots,r_{k-1}u_{k-1},r_ku_k,\dots,r_k u_n)$. We establish sharp $L^p$ estimates for $f\rightarrow {M}_{k,n}f$ which include the strong spherical maximal function for $k=n$ and the Stein spherical maximal function for $k=1$. The proof is based on a $TT^*$ argument presented in \cite{chen_strong_max} suitably modified to the $k$-parameter setting. We also construct a sharp example for the necessity of the range of $p$ for the $L^p$ boundedness of ${M}_{k,n}$.

</details>

### [A Hilbert space counterexample to the invariant subset problem](https://arxiv.org/abs/2612.17942)
*Catalin Badea, Francisco Calderaro, Waleed Noor et al.* · `math.FA` · arXiv:2612.17942v1 · relevance 0.17

- **In one sentence**: The paper constructs a bounded operator on an infinite-dimensional complex Hilbert space, with norm arbitrarily close to one, for which every nonzero vector is hypercyclic for both the operator and its adjoint, and it adapts the coupled-block method used for a recent invariant subspace counterexample.
- **In plain words**: This paper is about a question in functional analysis: can a linear transformation on an infinite-dimensional space be so "mixing" that every nonzero starting point, under repeated application, eventually comes arbitrarily close to every target point, and the same holds for its adjoint (the mirror-image operator). The authors answer yes by building such an example. They also report further facts about the repeated applications and about the operator's spectrum.
- **Why it matters**: It resolves a known open-style question (the invariant subset problem) by a counterexample, which clarifies what is and is not true for linear operators on Hilbert spaces. The text does not say what broader applications it may have, so its wider significance is uncertain.
- **Background needed**: - Hilbert space: an infinite-dimensional space of vectors with a notion of length and angle, the standard setting for quantum mechanics and signal analysis.
- Bounded linear operator: a linear map that does not stretch lengths by an unlimited factor; its norm measures the largest stretch.
- Hypercyclic vector: a starting vector whose orbit under repeated application of the operator comes arbitrarily close to every vector in the space.
- Adjoint operator T*: the mirror-image operator defined through the inner product.
- Invariant subspace problem: asks whether every operator has a closed subspace (other than trivial ones) that it maps into itself; the paper builds on a recent counterexample to this.
- Spectrum and essential spectrum: sets of complex numbers describing where the operator minus a scalar fails to be invertible, with the essential version ignoring certain small-perturbation effects. · level: research-level

<details><summary>Original abstract</summary>

We construct a bounded linear operator $T$ on (separable, infinite-dimensional, complex) Hilbert space such that every non-zero vector is hypercyclic for both $T$ and $T^*$. The norm of $T$ can be chosen arbitrarily close to one. We also describe further properties of the iterates of $T$ and $T^*$, as well as the spectrum and essential spectrum of $T$. The proof is based on a modification of the recent coupled-block construction yielding a counterexample to the invariant subspace problem.

</details>

## Complex analysis

### [Branch points and natural boundaries of solutions of nonlinear functional differential equations](https://arxiv.org/abs/2612.18014)
*Techheang Meng* · `math.CV` · arXiv:2612.18014v1 · relevance 0.12

- **In one sentence**: The paper studies a special pole-admitting solution of nonlinear first-order functional differential equations near a fixed point, showing it can continue analytically either to a single-valued function or to a multivalued function on an infinite-sheeted Riemann surface with a natural boundary, using Nevanlinna theory.
- **In plain words**: The paper looks at a particular kind of solution to certain nonlinear equations that relate a function's values at different points. These solutions have a pole (a point where the function blows up) at a fixed point. The authors prove such solutions exist and describe how they can be extended beyond their starting region, showing that one known singularity determines the structure of the others.
- **Why it matters**: Singularities and how far a function can be continued are basic questions in complex analysis, and the text suggests the equations' structure controls where singularities appear. The text does not indicate applications outside pure mathematics, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Functional differential equations: equations whose unknown function appears at several related points (e.g. f(z) and f(2z)), not just as a rate of change.
- Fixed point: a point z where the map sends z back to itself.
- Pole: a point where a function grows without bound, like 1/z at z=0.
- Analytic continuation: extending a function beyond its original domain while keeping it smooth.
- Riemann surface: a multi-layered domain on which a multivalued function becomes single-valued.
- Natural boundary: a curve beyond which a function cannot be extended at all.
- Nevanlinna theory: a branch of complex analysis that measures how fast meromorphic functions grow. · level: research-level

<details><summary>Original abstract</summary>

We study a special solution of some nonlinear first-order functional differential equations (FDEs) near a fixed point, which admits a pole at the fixed point. The existence of such solutions will be proved, and we will see that these special solutions can be analytically continued either to a single-valued function or to a multivalued function on an infinite-sheeted Riemann surface with a natural boundary. From the existence of one singularity, we can describe the structure of the singularities using the FDEs. We will use various tools, including Nevanlinna theory of composite functions and Nevanlinna theory on the complex plane and on the unit disk, to prove our results.

</details>

### [Bloch radius for meromorphic harmonic mappings](https://arxiv.org/abs/2612.18179)
*Md Firoz Ali, Shaesta Azim* · `math.CV` · arXiv:2612.18179v1 · relevance 0.10

- **In one sentence**: The paper shows that the Bloch radius is infinite for every planar meromorphic harmonic mapping in the class Har_p(D) with a simple pole at a point p in (0,1), and illustrates this with a normalized meromorphic harmonic Koebe mapping.
- **In plain words**: The paper studies a class of two-dimensional maps that are built from a function with a simple pole (a point where the function blows up in a controlled way) plus the conjugate of another function. For a Bloch-type measure of how far one can find an undistorted disk around points of the map, the authors find that this radius is infinite for every map in the class. They also check this on a specific example, a normalized meromorphic harmonic Koebe map, which they say recovers the known result for ordinary meromorphic functions.
- **Why it matters**: Earlier work gave only positive lower bounds for related radii under extra normalization conditions, so an exact answer of infinity is a sharper statement within this class. The text does not say what wider applications it has, so its broader significance is unclear from the excerpt alone.
- **Background needed**: - Analytic function: a complex function that is smooth and differentiable throughout a region.
- Meromorphic function: like an analytic function but allowed poles (points where it blows up).
- Simple pole: a blow-up point of order one.
- Harmonic mapping: a map f = h + conj(g) of the plane whose real and imaginary parts satisfy Laplace's equation; h and g are analytic.
- Unit disk D: the set of complex numbers with modulus less than 1.
- Bloch radius: the largest disk radius around points in which the map stays one-to-one (schlicht) in a controlled way; infinite means no such restriction arises.
- Koebe map: a classical extremal example in univalent function theory. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we investigate the Bloch radius $B_f$ of planar meromorphic harmonic mappings $f = h + \overline{g}$ belonging to the class $Har_p(\mathbb{D})$, where $h$ is analytic in $\mathbb{D} \setminus \{p\}$ with a simple pole at $p \in (0,1)$ and $g$ is analytic in $\mathbb{D}$. While recent works have established positive lower bounds for the radii of schlicht disks across normalized subclasses such as $K$-quasiregular, $(K,K')$-elliptic, and open mappings in $Har_p(\mathbb{D})$, we prove that $B_f = \infty$ for every mapping $f \in Har_p(\mathbb{D})$. We also illustrate this phenomenon via a normalized meromorphic harmonic Koebe mapping and note how it recovers the corresponding result for analytic meromorphic functions.

</details>

## Operator algebras and spectral theory

### [Gromov-Hausdorff continuity of quantum projective spaces](https://arxiv.org/abs/2612.18417)
*Jens Kaad, David Kyed* · `math.OA` · arXiv:2612.18417v1 · relevance 0.13

- **In one sentence**: The paper shows that the quantum metric structures on quantum projective spaces (as built by Mikkelsen and a co-author) depend continuously on the deformation parameter q in Rieffel's quantum Gromov-Hausdorff distance, and that at q=1 the commutative case recovers the classical Fubini-Study metric.
- **In plain words**: The paper studies a family of "quantum" versions of projective spaces, which are geometric shapes used in mathematics and physics, indexed by a number q. It shows that as q changes, these quantum spaces change smoothly rather than jumping, using a way of measuring distance between noncommutative spaces. When q reaches the value one, the construction becomes the ordinary, classical geometry of projective space with its standard Fubini-Study distance.
- **Why it matters**: It gives a precise sense in which a noncommutative deformation of a familiar space stays close to the classical one, which is the kind of check that makes quantum metric constructions trustworthy. The text does not say more about applications beyond this framework.
- **Background needed**: - Projective space: the set of lines through the origin in a vector space, a standard geometric object.
- Fubini-Study metric: the usual way of measuring distances on projective space.
- Quantum metric / noncommutative geometry: a generalisation of distance to algebras of operators where the order of multiplication matters.
- Gromov-Hausdorff distance: a way to measure how far apart two metric spaces are in shape; Rieffel's version extends it to quantum spaces.
- Deformation parameter q: a number that interpolates between a quantum (noncommutative) case and the classical case at q = 1.
- Continuity in q: the claim that small changes in q produce small changes in the quantum space, measured by this distance. · level: research-level

<details><summary>Original abstract</summary>

We study the quantum metric structure on the quantum projective spaces discovered by Mikkelsen and the first named author, and prove that these vary continuously in the deformation parameter q with respect to Rieffel's quantum Gromov-Hausdorff distance. In the commutative case, we show that the quantum metric structure agrees with that arising from the classical Fubini-Study metric on the underlying projective space, and thus obtain the classical metric as the limit when the deformation parameter tends to one.

</details>

### [Automorphisms of the Calkin algebra preserve the Fredholm index](https://arxiv.org/abs/2612.19007)
*Ilijas Farah* · `math.OA` · arXiv:2612.19007v1 · relevance 0.12

- **In one sentence**: The paper shows that every automorphism of the Calkin algebra preserves the Fredholm index, and as a consequence the image of the unilateral shift cannot be mapped to the image of its adjoint, answering a 1973 question of Brown, Douglas and Fillmore.
- **In plain words**: The Calkin algebra is a mathematical structure built from the bounded operators on an infinite-dimensional space, after ignoring the "compact" (essentially finite-dimensional) parts. This short paper asks whether structure-preserving relabelings of that algebra must respect a basic integer invariant called the Fredholm index. It finds that they must, and uses this to settle a question posed in 1973 about the shift operator and its adjoint.
- **Why it matters**: The question goes back to Brown, Douglas and Fillmore's work on extensions of operator algebras, a foundational thread in operator algebra theory. The result is a specific structural constraint on the Calkin algebra's symmetries, and the text does not indicate wider applications beyond that setting.
- **Background needed**: - Operator: a linear map acting on an infinite-dimensional space (like a function-transforming machine).
- Calkin algebra: the operators modulo the compact operators, a quotient algebra.
- Automorphism: a one-to-one, structure-preserving self-map of an algebra, i.e., a symmetry of it.
- Fredholm index: an integer measuring how far an operator is from being invertible, counting dimension of kernel minus cokernel.
- Unilateral shift: the operator that shifts a sequence one step along, and its adjoint, the backward shift.
- Adjoint: the operator's "transpose" with respect to the inner product. · level: research-level

<details><summary>Original abstract</summary>

Every automorphism of the Calkin algebra preserves the Fredholm index. In particular, no automorphism sends the image of the unilateral shift to the image of its adjoint, answering a 1973 question of Brown, Douglas and Fillmore.

</details>

## Algebra

### [Proof of the Abelian Quotients Conjecture for Finite Groups](https://arxiv.org/abs/2612.17646)
*Kyu-Hwan Lee, Fedor Levkovich-Maslyuk, Viktor Mirjani\'c et al.* · `math.GR` · arXiv:2612.17646v1 · relevance 0.30

- **In one sentence**: The paper proves that for a finite p-group G, the minimal faithful permutation degree of G/G' is at most that of G, hence that μ(G/N) ≤ μ(G) whenever G/N is abelian, resolving a conjecture of Kovács and Praeger.
- **In plain words**: This is about groups, which are collections of symmetries that can be combined, such as the ways you can rearrange objects. For each finite group, the paper looks at the smallest number of objects you need in order to act on them so that every symmetry of the group is visible (its "permutation degree"). The authors show that when you simplify a certain kind of finite group by collapsing it to a simpler, commutative version, this minimal number does not go up, which settles a question posed by Kovács and Praeger.
- **Why it matters**: The result answers a specific open conjecture in finite group theory, so it mainly matters to specialists. The text does not indicate wider applications beyond this area.
- **Background needed**: - Finite group: a group with finitely many elements, a set of symmetries closed under combining.
- Permutation representation: a way of realising a group's elements as rearrangements of a finite set.
- Faithful: the representation loses no information, so distinct group elements act differently.
- μ(G): the smallest size of such a set on which G acts faithfully.
- Commutator subgroup G': generated by "commutators", measuring how far a group is from being commutative (order of operations matters).
- Quotient G/N: the simpler group obtained by collapsing N to a single element; abelian means commutative.
- p-group: a finite group whose order is a power of a prime p. · level: research-level

<details><summary>Original abstract</summary>

For a finite group $G$, let $\mu(G)$ be the least degree of a faithful permutation representation of $G$. We prove that $\mu(G/G')\leq\mu(G)$ for every finite $p$-group $G$, which implies that $\mu(G/N)\le\mu(G)$ for all finite groups $G$ and normal subgroups $N$ such that $G/N$ is abelian. This resolves the conjecture originally made by Kov\'acs and Praeger in the affirmative.

</details>

### [Non-metric Levi-Civita products on Lie algebras](https://arxiv.org/abs/2612.17599)
*Javier R\'andez-Ib\'a\~nez, Gil Salgado* · `math.RA` · arXiv:2612.17599v1 · relevance 0.27

- **In one sentence**: The paper studies Levi-Civita-type products on Lie algebras defined by a nondegenerate bilinear form without any symmetry assumption, using Koszul-type identities, recovers and generalizes known criteria for flatness and left-symmetry, and characterizes flat Levi-Civita products and Milnor algebras.
- **In plain words**: This is a pure mathematics paper about a way of multiplying elements of an algebraic structure called a Lie algebra, using a built-in measuring rule (a bilinear form). The usual version of this product assumes a symmetry condition, and the authors drop that assumption. They use general identities of the Koszul type to work out when the resulting products behave nicely, and they give characterizations of two special cases: "flat" products and the Milnor algebras.
- **Why it matters**: The work extends classical results to a more general setting, which clarifies which earlier conclusions depend on the symmetry assumption. The text does not say more about applications; links to geometry, where Levi-Civita products come from, are suggested by the name but are not described in the excerpt.
- **Background needed**: - Lie algebra: a vector space with a bracket operation that is antisymmetric and satisfies the Jacobi identity; a standard object in algebra and geometry.
- Bilinear form: a rule taking two vectors to a number, linear in each; nondegenerate means it pins down the space without blind spots.
- Levi-Civita product: a way to multiply vectors, originally from Riemannian geometry, built from a metric; here generalized to a non-symmetric setting.
- Flat product: one where the associated structure has no curvature-like obstruction, roughly "trivial" in a precise sense.
- Left-symmetric (pre-Lie) product: a product whose associator is symmetric in its first two arguments; appears in deformation theory and geometry.
- Koszul-type identities: algebraic identities of the kind used in differential geometry to express a connection in terms of brackets and a form.
- Milnor algebra: a specific class of algebras named after John Milnor's work; the excerpt gives no further detail. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study Levi-Civita products defined by a nondegenerate bilinear form, without assuming any kind of symmetry, by means of Koszul-type identities on a Lie algebra $\mathfrak{g}$. We recover and generalize classical results on when the associated products are flat or define left-symmetric products on the Lie algebra $\mathfrak{g}$. We characterize flat Levi-Civita products, as well as the well-known Milnor algebras.

</details>

## Representation theory

### [Additive-multiplicative double Poisson vertex algebras](https://arxiv.org/abs/2612.18068)
*Zhuyang Li* · `math.QA` · arXiv:2612.18068v1 · relevance 0.33

- **In one sentence**: The paper introduces additive-multiplicative double Poisson vertex algebras and builds a graded Lie algebra whose Maurer–Cartan elements correspond bijectively to their structures.
- **In plain words**: This is an abstract algebra paper about a new kind of algebraic structure that mixes two ways of combining operations, addition and multiplication, in one framework. The authors start from a related algebraic object and construct a new graded Lie algebra, a kind of structured algebra of operations, whose special solutions (Maurer–Cartan elements) match one-to-one with these new structures.
- **Why it matters**: The work extends a line of research on double Poisson vertex algebras and related variants, so its main interest is in the internal theory of these structures. The text does not say what applications the framework has, so its wider relevance is uncertain.
- **Background needed**: - Poisson algebra: an algebra with a bracket operation satisfying rules similar to the commutator of physical quantities.
- Vertex algebra: an algebraic structure from conformal field theory, with operations indexed by a variable and a derivative.
- Double Poisson structure: a noncommutative generalization of Poisson brackets, using matrices of elements rather than single numbers.
- Graded Lie algebra: a Lie algebra whose elements carry a degree label, used to encode structures.
- Maurer–Cartan element: a special element of such an algebra whose existence is equivalent to a given structure satisfying its defining rules. · level: research-level

<details><summary>Original abstract</summary>

Motivated by double Poisson vertex algebras, double multiplicative Poisson vertex algebras and Poisson $H$-pseudoalgebras, we introduce additive-multiplicative double Poisson vertex algebras. Starting from an additive-multiplicative analogue of the graded Lie algebra governing double Lie algebra structures, we construct a graded Lie algebra whose Maurer--Cartan elements correspond bijectively to additive-multiplicative double Poisson vertex algebra structures.

</details>

### [Whittaker coefficients of cuspidal representations of symplectic and even orthogonal groups](https://arxiv.org/abs/2612.17567)
*Erez Lapid, Zhengyu Mao, Kazuki Morimoto* · `math.NT` · arXiv:2612.17567v1 · relevance 0.14

- **In one sentence**: The paper proves Whittaker period formulas for strongly generic cuspidal automorphic representations of symplectic and quasi-split even orthogonal groups over number fields (under temperedness at archimedean places), thereby establishing the Lapid-Mao conjectures in these cases.
- **In plain words**: This work is about the deep symmetry theory of number-theoretic objects called automorphic representations, which are built from groups of matrices. The authors show how a particular kind of coefficient attached to these objects, called a Whittaker coefficient, can be computed exactly in terms of other known quantities, for two families of groups. They prove this for the symplectic groups and for the even orthogonal groups, which together settle a set of predicted formulas for those cases.
- **Why it matters**: The Lapid-Mao conjectures predict how these coefficients relate to central L-values and a natural pairing, so proving them for these families tests and connects a large body of expected structure. The text does not say how far the results extend beyond the stated assumptions, such as temperedness, so the wider significance is best judged by specialists.
- **Background needed**: - Automorphic representations: symmetric, highly structured functions on groups of matrices over number fields, central to modern number theory.
- Symplectic and orthogonal groups: groups of matrices preserving a bilinear form; "even orthogonal" and "quasi-split" specify particular variants.
- Whittaker coefficients: integrals of an automorphic form against a special character, which detect whether a representation is "generic" (has a unique linear model of a certain type).
- Strongly generic and cuspidal: technical restrictions on the representations considered (roughly, generic in a strong sense, and not built from smaller pieces).
- L-values and adjoint L-value: analytic functions encoding arithmetic data; the formulas express Whittaker coefficients through these.
- Lapid-Mao conjectures: predicted precise formulas linking Whittaker coefficients to L-values and a Petersson pairing.
- Local methods: the proof reduces to local constants at each place, computed using test vectors, root exchange, and (archimedean) formal degrees and Plancherel measures.
- Tempered: a growth condition on representations at infinite places, assumed here. · level: research-level

<details><summary>Original abstract</summary>

We establish Whittaker period formulas for strongly generic cuspidal automorphic representations of symplectic groups and quasi-split even orthogonal groups over number fields, assuming temperedness at every archimedean place. In the orthogonal case, our main result is formulated for the full orthogonal group and allows arbitrary automorphic extensions of the generic character to its reflection stabilizer. We deduce the corresponding formula for the special orthogonal group as a corollary. Together with the symplectic result, this proves the Lapid-Mao conjectures for symplectic and quasi-split even special orthogonal groups under the stated temperedness assumption. The formulas relate Whittaker coefficients to the Petersson pairing, the adjoint L-value, and canonical local Whittaker forms, with the predicted finite factors. The proof combines symplectic automorphic descent with theta correspondence to reduce the global statement to the determination of local constants. At nonarchimedean places, including those of residue characteristic two, these constants are computed using explicit Howe test vectors and root exchange. At archimedean places, an argument using Plancherel density extends the formal-degree method from discrete series to tempered representations.

</details>

## Number theory

### [Torsion subgroups of Jacobians of intermediate modular curves](https://arxiv.org/abs/2612.18787)
*Elvira Lupoian* · `math.NT` · arXiv:2612.18787v1 · relevance 0.09

- **In one sentence**: For modular curves X between X_0(N) and X_1(N) with N prime at least 5, the paper shows that the torsion subgroup of Jac(X) over the field of definition of the cusps is generated by cuspidal divisor classes, up to p-primary torsion for primes p dividing 6k, where k is the degree of X → X_0(N).
- **In plain words**: This paper studies a family of geometric objects called modular curves, which are built from ways of labelling elliptic curves (shapes that also carry a group structure) with extra data. Each curve has a associated "Jacobian", a higher-dimensional object whose rational points of finite order form a group called the torsion subgroup. The main result says that, for these intermediate curves, this torsion group is essentially built from the simplest special points on the curve, the cusps, with a possible exception for certain small prime parts tied to 6k.
- **Why it matters**: Describing torsion points on Jacobians of modular curves is a central question in number theory, linked to counting rational points and to the arithmetic of elliptic curves. The text does not say more about the wider consequences, so its reach beyond this setting is unclear.
- **Background needed**: - Modular curve: a curve whose points parametrise elliptic curves with extra structure; X_0(N) and X_1(N) are standard examples.
- Jacobian: an algebraic group attached to a curve, whose points correspond to divisors (formal sums of points) up to equivalence.
- Torsion subgroup: the elements of finite order in that group.
- Cusps: special points at the 'boundary' of a modular curve, where divisors supported on them give explicit torsion classes.
- Degree of a cover: the number of sheets when one curve maps onto another.
- p-primary torsion: the part of the torsion whose order is a power of a prime p. · level: research-level

<details><summary>Original abstract</summary>

Let $X$ be a modular curve lying between $X_0(N)$ and $X_1(N)$ for a prime $N \ge 5$. In this paper, we prove that the torsion subgroup of the Jacobian of $X$ defined over the field of definition of the cusps is generated by classes of divisors supported on cusps, up to $p$-primary torsion with $p$ dividing for $6k$, where $k$ is the degree of the cover $X \rightarrow X_0(N)$.

</details>

### [Global saddle selection and exact absolute-instability boundaries for convection in porous media with throughflow](https://arxiv.org/abs/2611.17614)
*Oleg N. Kirillov* · `physics.flu-dyn` · arXiv:2611.17614v1 · relevance 0.08

- **In one sentence**: In the Darcy-Prats porous-medium convection problem with horizontal throughflow, the paper argues via saddle-point selection on the Fourier contour that one off-axis saddle pair governs the absolute-instability threshold, derives that threshold analytically, and links the resulting boundary curve to the elliptic curve 11a3 with series expansions and convergence radii.</one_liner>
<parameter name="plain">The paper studies when fluid heated from below in a porous material (like water in sand or metal foam) and pushed sideways by a steady flow starts to convect in a way that a small localized disturbance keeps growing at a fixed spot. It reports that only one specific pair of mathematical solutions matters across the whole parameter range, and it gives an exact formula for the threshold. The same reduction is said to carry over to several related setups, such as stronger drag, a magnetic field, and metallic foam.
- **Why it matters**: The text gives a proved, exact threshold rather than only numerical estimates, and it claims the selection argument transfers to several physical variants. Its link to the elliptic curve 11a3 is an unusual connection between fluid stability and arithmetic geometry; how far that connection extends beyond this model is not something the text establishes.
- **Background needed**: - Porous-medium convection: fluid flowing through a packed material heated from below; the Rayleigh number measures heating strength and the Péclet number measures the sideways throughflow speed.
- Absolute versus convective instability: a disturbance may drift away (convective) or grow in place (absolute); the absolute threshold is the onset of growth at a fixed point.
- Fourier and saddle-point methods: the growth is written as an integral over wavenumbers, and its size is found by deforming the integration path to pass through saddle points.
- Forchheimer drag, power-law fluids, anisotropic permeability: variants of how the material resists flow.
- Elliptic curves and genus-two families: objects from arithmetic geometry; the text uses them only as an algebraic description of the selected solutions.
- Series expansions and convergence radii: power series for the threshold and the radius within which they converge. · level: research-level

<details><summary>Original abstract</summary>

In the Darcy-Prats problem, horizontal throughflow leaves the temporal onset of convection unchanged but raises the heating required for a localized disturbance to grow at a fixed point. The saddle equations give five candidates, but only the saddles reached by deformation of the Fourier contour contribute to the growth. For $Ra>\pi^2$, $Pe>0$ we prove that the same off-axis pair contributes throughout the domain: no Stokes transition can change its contribution. Its growth gives a unique analytic absolute threshold, first reached by the lowest vertical mode. Rescaling transfers the selection to Forchheimer drag, transverse rolls of a power-law fluid, anisotropic permeability, an open upper boundary and a vertical magnetic field. A shift of the same growth function accounts for interphase heat exchange in a model of metallic foam. At prescribed throughflow the threshold increases strictly with either resistance coefficient. In particular, a vertical magnetic field raises the absolute threshold at fixed P\'eclet number. Tabulated thresholds check the reduction. Algebraic elimination gives the boundary polynomial, and frequency recovery selects its physical branch. At the Darcy level the selected saddles trace an arc of the elliptic curve 11a3, a degeneration of a genus-two family at nonzero shifted levels. Series inversion on this arc gives an integer weak-throughflow series and an all-order strong-throughflow expansion. Rational certificates establish the exact convergence radii of both series on the selected sheets.

</details>

## Algebraic geometry

### [The moduli of curves is stably rational for $g\leq 10$](https://arxiv.org/abs/2612.18104)
*\'Angel David R\'ios Ortiz* · `math.AG` · arXiv:2612.18104v1 · relevance 0.27

- **In one sentence**: The paper proves that the moduli space of complex genus-g curves is stably rational for all g ≤ 10, extending the known result for g ≤ 6 due to Kollár and Schreyer.
- **In plain words**: The paper studies the space of all curves of a given genus, where genus roughly counts the number of holes a curve has. It asks whether this space is "stably rational," meaning it can be described by coordinates after adding some extra simple dimensions. The authors show this holds for genus up to 10, which goes further than the earlier result covering genus up to 6.
- **Why it matters**: Knowing whether these spaces are rational is a basic question about their shape and structure, and the range of genera covered has grown. The text gives only the abstract, so I cannot say what methods made the extension possible or how far it may reach beyond this case.
- **Background needed**: - Curve: a one-dimensional algebraic object defined by polynomial equations over the complex numbers.
- Genus: a whole number measuring a curve's "holes" (a sphere has genus 0, a donut genus 1).
- Moduli space: a space whose points each represent one curve (up to isomorphism) of a given type.
- Rational variety: one whose points can be parametrized by rational functions, roughly, one that is birational to affine or projective space.
- Stably rational: rational after multiplying by a full projective space, a weaker condition that is easier to satisfy.
- Kollár and Schreyer: earlier work proving stable rationality for genus up to 6. · level: research-level

<details><summary>Original abstract</summary>

We prove that the moduli space of complex curves of genus $g$ is stably rational for $g\leq10$, extending the theorem of Koll\'ar and Schreyer for $g\leq6$.

</details>

### [Algebraic families of non-conjugate maximal tori](https://arxiv.org/abs/2612.19016)
*Sergei Gaifullin* · `math.AG` · arXiv:2612.19016v1 · relevance 0.11

- **In one sentence**: The paper constructs a series of smooth affine threefolds X_r whose automorphism groups contain r-parameter algebraic families of non-conjugate maximal tori.
- **In plain words**: The paper studies geometric spaces called affine threefolds, which are three-dimensional shapes defined by polynomial equations. Each space in a family X_r is built so that its symmetry group contains many "maximal tori" (the largest kind of simple, rotation-like sub-symmetries) that cannot be transformed into one another by the group's own rearrangements. The number of independent parameters labeling these inequivalent tori is r.
- **Why it matters**: The work shows that the usual expectation that maximal tori form a single conjugacy class can fail, and that the failure can be controlled by a parameter r. The text is brief, so its wider significance and connections to other areas are not clear from it alone.
- **Background needed**: - Affine variety: the set of solutions to polynomial equations, viewed as a geometric space.
- Threefold: a variety of dimension three.
- Automorphism group: the group of all structure-preserving self-maps of a variety.
- Torus: here, a group that looks like a product of copies of the multiplicative group of nonzero numbers; a maximal torus is one not contained in a larger torus.
- Conjugacy class: a set of objects that can be transformed into each other by conjugation, i.e., changing viewpoint by a group element.
- Parameter family: a collection of objects varying continuously or algebraically with r independent numbers. · level: research-level

<details><summary>Original abstract</summary>

We introduce a seria of smooth affine threefolds $X_r$ such that the variety $X_r$ admits $r$-parameter family of conjugacy classes of maximal tori in automorphism group.

</details>

## Topology

### [The metastable theory of Poincar\'e thickenings](https://arxiv.org/abs/2612.17700)
*John R. Klein* · `math.AT` · arXiv:2612.17700v1 · relevance 0.09

- **In one sentence**: The paper gives an obstruction to realizing a Poincaré thickening with a prescribed stable tangent fibration, describes the homotopy fiber of the stabilization map in the metastable range when that obstruction vanishes, and derives an obstruction and an infinite loop space approximation for embedded thickenings in a disk.
- **In plain words**: This is a research paper in topology, the study of shapes and how they can be deformed and embedded. It asks when a certain kind of "thickened" shape, a Poincaré thickening, can exist with a specified tangent structure, which is a way of describing how it sits locally in space. The authors give a test (an obstruction) that can rule such shapes out, and when the test passes they describe the structure of the relevant mapping spaces in a limited range of dimensions.
- **Why it matters**: The text only gives the main claims, not the detailed arguments or examples, so its significance beyond the specialist area is hard to judge. It seems to connect embedding questions (when a shape fits inside a disk) with approximations of spaces of embeddings by infinite loop spaces, which are central objects in homotopy theory.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space, such as a surface or a higher-dimensional analogue.
- Thickening: a larger space that wraps around a shape, like a tube around a curve; Poincaré thickenings are a homotopy-theoretic version of this.
- Tangent fibration: an assignment of a tangent-like structure at each point, describing how the shape is oriented locally.
- Stabilization map: a map that adds extra dimensions to a structure, and its homotopy fiber is the set of things that map to the same point, up to continuous deformation.
- Metastable range: a band of dimensions where approximations by simpler spaces are reliable.
- Obstruction: a computable quantity that is zero exactly when the desired object can exist.
- Infinite loop space: a space that can be deloop-ed indefinitely, a standard kind of object in homotopy theory. · level: research-level

<details><summary>Original abstract</summary>

We give an obstruction to the existence of a Poincar\'e thickening with prescribed stable tangent fibration. When the obstruction vanishes, we describe the homotopy fiber of the stabilization map in the metastable range. As an application, we give an obstruction to the existence of embedded thickenings in a disk and an infinite loop space approximation to the space of such embeddings. Smooth analogs are treated in an appendix.

</details>

### [Adams Classes as Characteristic Numbers via the Pontrjagin-Thom Isomorphism](https://arxiv.org/abs/2612.18149)
*Yuxuan Li* · `math.AT` · arXiv:2612.18149v1 · relevance 0.08

- **In one sentence**: The paper gives a cobordism-theoretic reading of the Adams spectral sequence for stable homotopy groups of spheres, assigning characteristic-number formulas to bar representatives of Tor classes over the Steenrod algebra, and recovers the Lannes-Miller formula for Kervaire classes while computing formulas for h_i h_j and the Burklund-Xu family h_j^3.</one_liner>
<parameter name="plain">Mathematicians want to know the stable homotopy groups of spheres, which are hard to compute directly. This paper translates a standard computational tool, the Adams spectral sequence, into a geometric language about manifolds with a fixed kind of structure, where each algebraic class is read off as a formula built from geometric measurements. The abstract reports that this recovers a known formula for Kervaire invariant classes and gives new formulas for two specific families of classes.
- **Why it matters**: It offers a geometric way to attach concrete formulas to algebraic classes that are otherwise hard to interpret, which may help in understanding the structure of the sphere's homotopy groups. The abstract does not say how far the formulas extend beyond the cases it treats, so the wider payoff is uncertain.</patch>
<parameter name="background">- Stable homotopy groups of spheres: a central, hard-to-compute invariant in algebraic topology.
- Pontrjagin-Thom isomorphism: a correspondence between these groups and cobordism classes of framed manifolds (manifolds with extra structure that lets them be compared).
- Adams spectral sequence: an algebraic machine, built from the Steenrod algebra (operations on cohomology), that approximates these groups in stages.
- Tor over the Steenrod algebra: the algebraic objects the spectral sequence computes; "Adams 2-line" and "3-line" refer to particular rows of this computation.
- Kervaire invariant: a mod-2 invariant of framed manifolds, important in the history of this subject.
- Characteristic numbers: numbers computed from a manifold's geometry that act as invariants of its cobordism class.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The Pontrjagin-Thom isomorphism identifies the stable homotopy groups of spheres with the cobordism groups of stably framed manifolds. The Adams spectral sequence is a powerful tool for computing the stable homotopy groups of spheres. This paper studies how the Adams spectral sequence can be interpreted geometrically on the cobordism side, following Laures and Lannes-Miller. Building on the generalized Pontrjagin-Thom isomorphism for manifolds with corners, we give a cobordism-theoretic interpretation of the Adams tower and establish a general procedure that assigns a characteristic-number formula to each bar representative of a class in Tor over the Steenrod algebra. More precisely, for a framed manifold arising as the deepest corner of an $(O,\text{fr})^n$-manifold, the corresponding Adams $E_2$-class is evaluated by an explicit characteristic-number formula. As applications, we recover the characteristic-number formula for Kervaire invariant classes in Lannes-Miller and compute formulas for the Adams 2-line classes $h_i h_j$ and for the Adams 3-line Burklund-Xu family $h_j^3$.

</details>

## Dynamical systems

### [Connes-Stormer Bernoulli shifts of same entropy are isomorphic](https://arxiv.org/abs/2612.17299)
*Remus Nicoara, Sorin Popa* · `math.OA` · arXiv:2612.17299v1 · relevance 0.14

- **In one sentence**: The paper proves that Connes–Størmer Bernoulli shifts on the hyperfinite II₁ factor are classified up to conjugacy by entropy alone, with the conjugacy able to carry the canonical Cartan subalgebra of one shift onto the other, and gives the equivalent classical statement for Bernoulli shifts with finite bases.
- **In plain words**: The paper studies a family of random-like symmetric systems, called Bernoulli shifts, which are described by a single number, their entropy (a measure of how much randomness or information they produce per step). The authors show that two such systems with the same entropy can be translated into each other in a structure-preserving way, so entropy is the only thing that distinguishes them. The proof builds this translation step by step, by repeatedly extracting fair coin-flip-like pieces while keeping track of how the systems are generated and how they differ by finitely many changes.
- **Why it matters**: This settles a classification question for a well-studied family of operator-algebra and ergodic-theory objects, showing that entropy is a complete invariant in this setting. The text does not say how far the method extends beyond these shifts, so any wider connections should be treated as unclear.
- **Background needed**: - Bernoulli shift: a process made of repeated independent draws from a fixed set of symbols, viewed as a symmetry (a transformation) acting over time.
- Entropy: a single number measuring the average randomness or information per symbol; two systems are isomorphic if one can be mapped onto the other preserving their structure.
- Conjugacy / isomorphism: a structure-preserving bijection between two systems, so they count as the same up to relabeling.
- Hyperfinite II₁ factor: a standard infinite-dimensional "noncommutative" analogue of measure-theoretic probability spaces, built from matrices.
- Cartan subalgebra: a distinguished maximal commutative piece of such an algebra, playing the role of the underlying classical coordinates.
- Equal-product equivalence relation: a way of declaring two sequences equivalent if they differ in finitely many coordinates while keeping the product of coordinates equal.
- Dyadic odometer: a standard model of an adding-machine-like transformation built from binary digits, used as an intermediate step in the construction. · level: research-level

<details><summary>Original abstract</summary>

We prove that the Connes--St{\o}rmer Bernoulli shifts of the hyperfinite II$_1$ factor are classified up to conjugacy by their entropy. The conjugacy can be chosen to carry the canonical Cartan subalgebra of one shift onto that of the other. Equivalently, two classical Bernoulli shifts with finite bases of equal entropy admit a measurable conjugacy that also identifies their equal-product equivalence relations on finite changes of coordinates. The proof first removes finitely many integer constraints from substitutions of equal weight. It then constructs an isomorphism over a dyadic odometer by successive extraction of fair bits, with simultaneous control of generation and finite changes. A Bernoulli clock and a synchronized variable-length coding remove the auxiliary factors.

</details>

### [Reducible Zero Lyapunov Invariant Curves in Strongly Dissipative Quasiperiodically Forced 2D Maps](https://arxiv.org/abs/2612.18302)
*Rafael Martinez-Vergara, Joan Carles Tatjer* · `math.DS` · arXiv:2612.18302v1 · relevance 0.14

- **In one sentence**: The paper studies a family of strongly dissipative quasiperiodically forced 2D maps and establishes existence of attracting compact invariant sets, persistence of reducible analytic invariant curves, a parameter surface with zero normal Lyapunov exponent, and normally attracting invariant surfaces connecting nearby invariant curves.
- **In plain words**: The paper looks at a simple model of a system that is repeatedly nudged by an outside rhythm that never exactly repeats, with a state made of two numbers plus a phase on a circle. For small strength of the coupling, the authors show that certain smooth, orderly invariant curves survive in the two-dimensional version of the model. They also find a surface of parameter values where one such curve has a neutral direction of stability.
- **Why it matters**: Such quasiperiodically forced systems are a standard test case for how simple, predictable motion can persist under non-repeating external driving, which matters for strange attractors and nonlinear oscillators. The text does not explicitly claim applications beyond this mathematical setting, so broader relevance is unclear from the abstract alone.
- **Background needed**: - A discrete dynamical system: a rule that maps a state to a new state at each time step.
- Quasiperiodic forcing: an external driving with a rhythm that is not a repeating cycle (frequency incommensurate with the circle), so the drive never exactly returns.
- Invariant curve/set: a shape in state space that orbits starting on it stay on.
- Reducible: the motion on the curve can be transformed into a simple rotation-like form.
- Lyapunov exponent: a rate at which nearby orbits diverge or converge; negative means attracting, zero means neutral in that direction.
- Dissipative: the system loses volume over time, so orbits tend to settle onto attractors.
- Persistence: a structure that exists in a simple model still exists after a small change to the model.
- Analytic / smooth: functions that are very regular (infinitely differentiable, or given by convergent power series). · level: research-level

<details><summary>Original abstract</summary>

In this work we introduce a family of strongly dissipative quasiperiodically forced nonlinear two-dimensional discrete dynamical systems given by $F(x,y,\theta)=(h(x)+b_0g(\theta)+y,b_1x,\theta+\omega)$ where $(x,y,\theta)\in\mathbb{R}^2\times\mathbb{T}$, $\omega\not\in2\pi\mathbb{Q}$, $(b_0,b_1)\in\mathbb{R}^2$, $h\colon\mathbb{R}\to\mathbb{R}$ and $g\colon\mathbb{T}\to\mathbb{R}$ are smooth functions. This family is a natural extension of the quasiperiodically forced one-dimensional family of nonlinear discrete dynamical systems given by $(x,\theta)\to(h(x)+b_0g(\theta),\theta+\omega)$. Assuming $|b_0|$ and $|b_1|$ are sufficiently small, we establish the following results. If the map $h$ is constrained in suitable sense by a linear map, then there exists a compact and connected invariant set that attracts every orbit. Under weaker assumptions on $h$, any $\pi$-antisymmetric analytic reducible invariant curve of the one-dimensional system persists in the two-dimensional system. If $h$ depends on a parameter $a\in\mathbb{R}$, we prove that there is a smooth surface $a=a(b_0,b_1)$ in the parameter space on which there exists a $\pi$-antisymmetric analytic reducible invariant curve with a zero normal Lyapunov exponent. Finally, if two smooth invariant curves are sufficiently close, then there exists a normally attracting invariant surface connecting them.

</details>

## Combinatorics

### [Stability theorems for subsequence sum sets](https://arxiv.org/abs/2612.18945)
*Jagannath Bhanja* · `math.CO` · arXiv:2612.18945v1 · relevance 0.15

- **In one sentence**: The paper proves stability results for subsequence sum sets: if the set of subsequence sums of a sequence of natural numbers is only slightly larger than its minimum possible size, the sequence must lie inside a short arithmetic progression, with analogous results for a variant of subset and subsequence sum sets.
- **In plain words**: The paper studies a counting question: given a list of whole numbers, how many distinct totals can you make by adding up some of its entries? It is known that this count is smallest exactly when the list is an evenly spaced progression like 3, 6, 9, 12. The authors show that if the count is only a little above that minimum, the list must still be closely confined to a short evenly spaced progression.
- **Why it matters**: Stability theorems say that near-extremal cases look like the extremal case, which is a common theme in additive combinatorics. The text does not say how the results connect to other areas, so the wider significance is unclear from this excerpt alone.
- **Background needed**: - Sequence of natural numbers: a list of positive whole numbers (repeats allowed).
- Subsequence sum set: all distinct totals obtained by adding some entries of the list.
- Arithmetic progression: numbers evenly spaced by a fixed step, e.g. 2, 5, 8, 11 (step 3).
- Extremal result: a known fact that a quantity is smallest (or largest) only for a specific structure.
- Stability theorem: a result saying that if a quantity is close to its extreme, the object is close to the extremal structure.
- Additive combinatorics: the study of how sums of sets of numbers behave. · level: research-level

<details><summary>Original abstract</summary>

It is well known in additive combinatorics that the subsequence sum set of a sequence of natural numbers is minimized if and only if the sequence is an arithmetic progression with the common difference and the initial term being the same. In this paper, we prove that if the subsequence sum set contains a few more terms than the lower bound, then the sequence must be contained in such an arithmetic progression whose length is not large. We also prove similar results for a variant of the subset and subsequence sum sets.

</details>

### [Symplectic graphs over finite rings with a unique nonzero proper ideal via affine designs](https://arxiv.org/abs/2612.17979)
*Anwita Bhowmik, Bart De Bruyn, Sergey Goryainov et al.* · `math.CO` · arXiv:2612.17979v1 · relevance 0.11

- **In one sentence**: The paper links symplectic divisible design graphs over finite commutative local rings with a unique nonzero proper ideal to divisible design graphs built from affine designs, classifies those coefficient rings into two families, and distinguishes graphs with identical divisible-design parameters by the existence of an independent transversal of the canonical partition.
- **In plain words**: The paper studies a family of networks (graphs) whose vertices and connections are defined by a special kind of arithmetic over small finite number systems. It shows these networks are tied to a known construction based on affine designs, which are arrangements of points into blocks with regular overlap rules. The authors also sort the underlying number systems into two groups, and find that graphs with the same overall counting pattern can still be told apart by a finer structural test.
- **Why it matters**: Graphs with matching parameters that differ in structure are a standard way to probe what coarse counts fail to capture, so the result is of interest to specialists in algebraic combinatorics. The text does not say what wider applications it may have, so its reach beyond this area is unclear.
- **Background needed**: - Graph: a set of vertices joined by edges, here built from algebra over a finite ring.
- Finite commutative local ring with a unique nonzero proper ideal: a small finite arithmetic system with a single nontrivial layer of substructure.
- Affine design: an arrangement of points into blocks where every pair of points lies in a fixed number of blocks.
- Divisible design graph: a graph whose vertices split into classes with regular connection counts, generalising strongly regular graphs.
- Symplectic form: a specific kind of bilinear pairing used to decide adjacency.
- Canonical partition and independent transversal: a split of vertices into classes, and a selection of one vertex per class with no edges among the chosen vertices. · level: research-level

<details><summary>Original abstract</summary>

We establish an explicit connection between symplectic divisible design graphs over finite commutative local rings with a unique nonzero proper ideal and divisible design graphs constructed from affine designs. We also prove that the coefficient rings under consideration belong to exactly two families. The corresponding symplectic graphs have identical divisible-design parameters but distinguished by the existence of an independent transversal of the canonical partition.

</details>

## Numerical analysis

### [An efficient two-grid mixed finite element method for the Swift--Hohenberg equation](https://arxiv.org/abs/2612.17618)
*Quan Bui, Liet Vo* · `math.NA` · arXiv:2612.17618v1 · relevance 0.23

- **In one sentence**: A stability and error analysis of a two-grid mixed finite element scheme, combined with Crank–Nicolson time stepping, for the nonlinear fourth-order Swift–Hohenberg pattern-formation equation.
- **In plain words**: This paper is about a faster way to compute numerical solutions of the Swift–Hohenberg equation, a model used to describe pattern formation such as stripes or spots forming in physical systems. The method first solves the hard nonlinear problem on a coarse grid of points, then solves a simpler linearized problem on a finer grid. The authors report theoretical error bounds and tests showing it matches the accuracy of the standard approach while running much faster.
- **Why it matters**: Speeding up accurate simulations of pattern-forming equations matters for anyone modeling systems where computation is costly, and the paper gives both proofs and experiments. The reported speedup of about 21.5 on the finest mesh comes from the authors' own numerical tests, and the text does not show how well it transfers to other problems.
- **Background needed**: - Partial differential equation (PDE): an equation relating a function to its rates of change in space and time.
- Swift–Hohenberg equation: a nonlinear PDE used as a simple model of pattern formation.
- Finite element method: a standard technique that approximates a solution by piecewise simple functions on a mesh of small cells.
- Mixed finite element method: a variant that introduces an extra unknown so that a higher-order equation can be handled as a system of lower-order ones.
- Two-grid method: solve a nonlinear problem roughly on a coarse mesh, then correct it cheaply on a fine mesh using a linear solve.
- Crank–Nicolson: a time-stepping scheme that is second-order accurate in the time step.
- Error estimate and convergence order: bounds on how far the numerical answer is from the true one, and how quickly this gap shrinks as the mesh is refined. · level: research-level

<details><summary>Original abstract</summary>

This paper is concerned with the stability and error estimates of a two-grid mixed finite element method for the Swift--Hohenberg equation. The proposed method combines the Crank--Nicolson time discretization with a two-grid finite element approximation, in which the nonlinear problem is solved on a coarse grid followed by a linearized problem on a fine grid. A new stability estimate is established for the coarse-grid approximation, and optimal error estimates of order $O(h^{q+1}+H^{2(q+1)}+\tau^2)$ are derived for the fine-grid approximation. Numerical experiments are also provided to validate the theoretical results and demonstrate the computational efficiency of the proposed method. The numerical results show that the two-grid method achieves the same convergence order as the standard fully implicit mixed finite element method while significantly reducing the CPU time, with a speedup of approximately $21.5$ on the finest mesh.

</details>

### [Convergence of ALE interface tracking methods for fluid-structure interaction with a moving interface](https://arxiv.org/abs/2612.17789)
*Buyang Li, Qiqi Rao, Pengtao Sun* · `math.NA` · arXiv:2612.17789v1 · relevance 0.18

- **In one sentence**: Proves optimal-order error estimates for a fully discrete, monolithic P_k-P_{k-1}-P_k ALE finite element scheme (k≥2) for fluid-structure interaction with a solution-driven moving interface, including geometric errors from the unknown interface motion, and adds an initial correction term to get the rates.
- **In plain words**: This paper is about computer simulations of a fluid interacting with a flexible structure, such as blood moving past a vessel wall, where the boundary between the two moves as part of the solution. The authors prove mathematically how accurate their numerical method is as the computational mesh gets finer and the time steps get smaller. They also run two-dimensional test computations that the text says support the error analysis.</plain>
<parameter name="why">Reliable numerical methods for moving-boundary fluid-structure problems matter in engineering and biomedical modeling, and proofs of convergence give confidence in such simulations. The abstract does not say how the method compares with other approaches, so its wider practical impact is unclear from this text alone.
- **Background needed**: - Fluid-structure interaction (FSI): a fluid and a solid deformable body influence each other, e.g. water and an elastic wall.
- Finite element method: splits a domain into small pieces (a mesh) and approximates the solution on them; "P_k" denotes the polynomial degree used for each unknown.
- ALE (arbitrary Lagrangian-Eulerian) approach: lets the computational mesh move so it can follow a moving interface, with an extra unknown describing mesh motion.
- Convergence rate: how fast the numerical error shrinks as the mesh is refined; "optimal" means it matches the best rate the method can achieve.
- Monolithic scheme: fluid, structure and mesh are solved together in one system rather than alternately.
- Sobolev norms (H^1, L^2, L^∞ in time): ways of measuring error in size and smoothness of functions. · level: research-level

<details><summary>Original abstract</summary>

The convergence of arbitrary Lagrangian-Eulerian (ALE) finite element methods for fluid-structure interaction (FSI) problems with a solution-driven moving interface is studied in this paper. In addition to the finite element approximation errors, the geometric approximation errors due to the unknown interface motion and mesh evolution are considered as well within the ALE frame. By adding an initial correction term to the numerical scheme, the optimal convergence rates of fluid velocity, structural displacement and ALE mesh motion in L^\infty(0,T;H^1) norm, as well as of pressure in L^\infty(0,T;L^2) norm, are proved for a fully discrete, monolithic P_k-P_{k-1}-P_k finite element method with k>=2 which tracks the unknown moving interface using the ALE approach. Numerical experiments in two dimensions are presented to support the theoretical error analysis.

</details>

## Logic and foundations

### [From Ecumenical Proof Theory to Automation: A Tribute to Luiz Carlos Pereira](https://arxiv.org/abs/2612.18575)
*Elaine Pimentel, Carlos Olarte, Joaquim Waddington et al.* · `cs.LO` · arXiv:2612.18575v1 · relevance 0.11

- **In one sentence**: A proof-theoretic framework that unifies classical and intuitionistic logic in one system, building on Prawitz's 2015 work, with polarity-based calculi, modal extensions, a recovered Krauss manuscript, and a lightweight ecumenical proof assistant.
- **In plain words**: This paper is a tribute to the logician Luiz Carlos Pereira and gathers a decade of work on a way of doing logic that lets two rival styles of reasoning live inside one system. The "classical" style accepts every statement is either true or false, while the "intuitionistic" style insists on actually constructing a proof before accepting a claim. The authors also recover older, unpublished notes by Krauss that anticipate these ideas, and they describe a small software tool for experimenting with such mixed systems.
- **Why it matters**: The text presents a unified library of proof systems, semantic results and a prototype proof assistant, which may matter for people designing automated reasoning tools that mix logics. The text does not show how widely this framework has been adopted or how it compares in performance with other tools, so its practical reach is unclear.
- **Background needed**: - Proof theory: the study of what counts as a valid proof and how proofs are structured.
- Classical logic: accepts that every statement is true or false, and allows proofs by contradiction.
- Intuitionistic logic: requires a constructive proof before accepting a claim; rejects some classical shortcuts.
- Natural deduction and sequent calculi: two standard formal styles for writing proofs.
- Prawitz (2015): a foundational paper that this work extends.
- Kripke semantics: a way of giving meaning to logics using possible worlds, used here for modal (necessity/possibility) extensions.
- Glivenko-type results: relationships showing which classical theorems follow from intuitionistic ones after a double-negation translation.
- Proof assistant: software that checks formal proofs automatically. · level: research-level

<details><summary>Original abstract</summary>

This paper develops an ecumenical proof-theoretic framework unifying classical and intuitionistic logics within a single system. Building on Prawitz's 2015 seminal work, we consolidate a decade of work on natural deduction, sequent calculi, pure and harmonic systems, semantics, and Glivenko-type results. A key contribution is the recovery and formalisation of unpublished work by Krauss, which anticipates modern ecumenical ideas by distinguishing constructive from non-constructive reasoning. We present a unified library including Prawitz-style systems, polarity-based calculi ensuring non-collapse, modal extensions via Kripke semantics, and a comparison with alternative approaches such as Barroso-Nascimento's system $\ECI$. Finally, we introduce a lightweight ecumenical proof assistant, supporting experimentation with mixed logical systems and connecting proof-theoretic foundations with practical automation.

</details>

### [Lindel\"of Spaces of Baire-One Functions: Luzin Sets and Independence](https://arxiv.org/abs/2612.18942)
*Alexander V. Osipov, Evgenii Reznichenko* · `math.GN` · arXiv:2612.18942v1 · relevance 0.09

- **In one sentence**: The paper studies when the space of Baire-one functions on a separable metrizable space is Lindelöf, showing this depends on set-theoretic axioms beyond ZFC, with Borel's conjecture giving one direction and Luzin sets, diamond, and Cohen extensions giving the other.
- **In plain words**: This is about a question in set theory: for a certain kind of space of well-behaved functions (Baire-one functions, which are limits of continuous functions), does a basic "every open cover can be trimmed to a countable subcover" property hold? The authors show the answer cannot be settled by the standard axioms of mathematics (ZFC) alone. They tie one side to Borel's conjecture and the other side to other extra set-theoretic assumptions and models.
- **Why it matters**: The result pins down an independence phenomenon, meaning the question is decided by which extra axioms one adopts, which is of interest to set theorists and topologists. The text does not indicate applications beyond this area, so broader significance is unclear from the abstract alone.
- **Background needed**: - Separable metrizable space: a set with a notion of distance and a countable dense subset, generalizing the real line.
- Baire-one function: a function that is a pointwise limit of continuous functions.
- Pointwise convergence topology: functions are close when their values are close at each point.
- Lindelöf property: every open cover has a countable subcover.
- ZFC: the standard axioms of set theory (with the axiom of choice); "independent of ZFC" means neither provable nor refutable from them.
- Borel's conjecture, Luzin sets, Jensen's diamond principle, Cohen extensions: extra set-theoretic principles or forcing constructions used to build models where the question has different answers.
- Rothberger property: a strong covering property of the space itself, which the paper shows is implied by Lindelöf-ness of the function space. · level: research-level

<details><summary>Original abstract</summary>

For a separable metrizable space $X$, let $B_1(X)$ be the space of real-valued Baire-one functions with the topology of pointwise convergence. We show that the existence of an uncountable separable metrizable space $X$ with Lindel\"of $B_1(X)$ is independent of ZFC. The negative direction follows from Borel's conjecture, since we prove that Lindel\"ofness of $B_1(X)$ implies the Rothberger property of $X$. On the positive side, we show that for every Luzin set $X$ and metrizable $Y$, the space $B_1(X,Y)$ is an $F_{\sigma\delta}$-subset of $Y^X$, and is $K_{\sigma\delta}$ when $Y$ is compact. For dense Luzin sets with no nonempty countable open subsets, we characterize Lindel\"ofness through reflection properties of compact sets of colorings and their countable projections. These properties yield examples under Jensen's diamond and in Cohen extensions for which even $B_1(X)^\omega$ is Lindel\"of.

</details>

## Mathematical physics

### [Universal Properties of the Flag of a Unitarily Invariant Ensemble of Random Matrices](https://arxiv.org/abs/2612.18334)
*A. S. Il'yn, A. V. Kopyev, V. A. Sirota et al.* · `math-ph` · arXiv:2612.18334v1 · relevance 0.12

- **In one sentence**: For a general unitarily invariant random complex matrix ensemble, the expectation of a particular power-law combination of leading principal minors of the Gram matrix (the "flag") is shown to be a symmetric function of the exponents, with stochastic identities derived from this.
- **In plain words**: The paper studies random grids of numbers built from complex matrices, specifically the nested square blocks taken from the top-left corner of a random Gram matrix. It shows that the average of one special combination of these blocks, raised to chosen powers, does not depend on the order of those powers, and it derives identities that hold for any matrix ensemble with this kind of symmetry.
- **Why it matters**: The results are exact mathematical identities that hold regardless of which specific random ensemble is used, which is what "universal" means here. The abstract suggests possible use in quantum tomography and in statistics of complex quantum systems, but it does not show such applications, so that link remains speculative.
- **Background needed**: - Random matrix: a matrix whose entries are random numbers drawn from some distribution.
- Unitarily invariant ensemble: a family of random matrices whose statistics do not change when the matrix is rotated by a unitary transformation (a complex-valued rotation that preserves lengths).
- Gram matrix: a matrix formed by multiplying a matrix by its conjugate transpose; it is always positive semidefinite.
- Leading principal minor: the determinant of the top-left k-by-k block of a matrix; the "flag" is the sequence of these.
- Haar measure: the uniform way of averaging over unitary transformations.
- Symmetric function: a function unchanged when its inputs are permuted.
- Stochastic identity: an exact equation relating averages of random quantities. · level: research-level

<details><summary>Original abstract</summary>

We consider the properties of correlators constructed from the set of leading principal minors of a random Gram matrix (the flag) for an arbitrary unitarily invariant ensemble (UIE). It is shown that the mathematical expectation of a certain special power-law combination of the flag elements is a symmetric function of the exponents. The proof is based on a reduction to the action of $U(2)$ in two-dimensional subspaces, factorization of the flag elements, and evaluation of integrals over the Haar measure. As a consequence, nontrivial stochastic identities valid for the flag elements of an arbitrary UIE of complex matrices are obtained. These results may find application in quantum tomography and in the statistical theory of complex quantum systems.

</details>

### [Real Spectral Theory](https://arxiv.org/abs/2612.18336)
*Arkadiusz jadczyk* · `math.FA` · arXiv:2612.18336v1 · relevance 0.09

- **In one sentence**: A self-contained, elementary proof of the spectral theorem for bounded self-adjoint operators that works equally in real and complex Hilbert spaces, avoiding complexification and Gelfand theory and following the Lusternik–Sobolev route via square roots and the binomial series.
- **In plain words**: This paper is a textbook-style account of the spectral theorem, a central result about symmetric operators (matrix-like objects acting on spaces of functions or vectors). Its main point is that the theorem can be proved the same way whether the numbers involved are real or complex, without first extending real spaces to complex ones. The author builds the tools step by step, from square roots of positive operators to a way of splitting an operator into parts, and states without full proof the final measure-theoretic steps, referring to the literature for those.
- **Why it matters**: The text presents a pedagogical reorganization of a known theorem rather than a new result, so its value lies in clarity and in showing which steps need complex numbers. Its relevance to applications in physics is not discussed in the text, so I would not assume a direct connection beyond the general mathematical toolkit.
- **Background needed**: - Hilbert space: a complete vector space with an inner product (a generalized notion of length and angle).
- Bounded operator: a linear map on such a space that does not stretch vectors by an unlimited factor.
- Self-adjoint operator: an operator equal to its own adjoint, the infinite-dimensional analogue of a real symmetric matrix.
- Spectrum: the set of numbers λ for which A − λI fails to have a bounded inverse, roughly the "eigenvalues" in a generalized sense.
- Spectral theorem: the statement that a self-adjoint operator can be decomposed into a weighted sum (integral) over its spectrum.
- Functional calculus: a way of applying functions such as square roots to operators.
- Complexification: extending a real space to a complex one, the standard route the paper avoids. · level: research-level

<details><summary>Original abstract</summary>

We give a self-contained account of the spectral theorem for bounded self-adjoint operators that holds, with the same proofs, in real and in complex Hilbert spaces. Neither complexification nor Gelfand theory is used. Following the elementary route of Lusternik and Sobolev, we first construct the positive square root of a positive operator from the binomial series, derive from it the polar decomposition and the positive and negative parts of a self-adjoint operator, and define the resolution of the identity directly from the kernels of the positive parts of $A-\lambda I$. The polynomial and continuous functional calculus, the relation between the spectrum and the resolution of the identity, spectral integrals, the spectral measure and the Borel functional calculus follow; for the measure-theoretic steps we state the results and refer to the literature. In the complex case all commutation statements hold for antilinear as well as for linear operators. Two appendices show that the completion of a real pre-Hilbert space is its dual, and prove the Cauchy product theorem in Banach algebras.

</details>

## Optimization and control

### [Dual-Ascent Dynamics for Optimal Transport: Continuum Limits and Convergence Rates](https://arxiv.org/abs/2612.18090)
*Likhit Ganedi, Hicham Kouhkouh* · `math.OC` · arXiv:2612.18090v1 · relevance 0.19

- **In one sentence**: The paper analyzes a regularized dual-ascent flow for Kantorovich optimal transport, proving a discrete-to-continuum limit, long-time convergence of the induced transport maps (including when the optimal map is discontinuous), and logarithmic and, for power costs with annealing, algebraic convergence rates.
- **In plain words**: The paper studies a way of computing the cheapest way to move one pile of material into another shape, such as matching one distribution of points to another. The method adjusts a pair of "price" functions step by step, and the authors smooth these updates slightly so the process can be analyzed as a continuous flow. They show that, as time goes on, the resulting rules for moving material approach the best possible ones, and they give how fast this happens.
- **Why it matters**: Dual-ascent methods are widely used for computing optimal transport in practice and often work well, but the text notes they lacked a complete convergence theory; this paper aims to supply one. Its results may matter to people building numerical solvers for transport problems, though the text itself does not describe applications beyond this motivation.
- **Background needed**: - Optimal transport: finding the lowest-cost way to rearrange one distribution of mass into another.
- Kantorovich dual: an equivalent reformulation using pairs of "potential" (price) functions; maximizing it gives the optimal cost.
- Dual ascent: an iterative method that improves the dual objective step by step.
- Mollification: slightly smoothing a function; the "scale" sets how strong the smoothing is.
- Continuum limit: the behavior of a discrete, step-by-step scheme as the steps become infinitely fine.
- c-transform: a standard operation that pairs each potential with its best matching counterpart; the "restoration defect" concerns how this operation interacts with the dynamics.
- Convergence rate: how quickly the error shrinks over time (logarithmically or algebraically). · level: research-level

<details><summary>Original abstract</summary>

We study a regularized dual-ascent evolution driven by the measure-valued first variation of the Kantorovich dual energy. The regularization alters only the dynamics leaving the Kantorovich problem unchanged. We prove a discrete-to-continuum limit and characterize the limiting dynamics, including a restoration defect generated by the double $c$-transform. For every fixed mollification scale, we show that the transport maps generated by the dynamics converge in the long-time limit to the optimal transport maps. Our convergence results hold without a priori Hessian bounds and even when the optimal map is discontinuous. Assuming only upper bounds on the densities, we also prove a stability estimate that controls transport-map errors by the dual energy gap for general costs. This yields a logarithmic convergence rate independent of the mollification scale. For power costs, an annealing schedule for the scale improves this to an algebraic rate. Our analysis is motivated by dual-ascent methods for computational optimal transport, which perform remarkably well in practice, but lack a complete convergence theory. The general discrete-to-continuum framework provides an analytical foundation for understanding such methods and designing new dual-ascent schemes.

</details>

### [Limits of Laguerre graph Laplacians and transport derivatives](https://arxiv.org/abs/2612.18578)
*Th\'eo Lavier, Liam Llamazares-Elias* · `math.OC` · arXiv:2612.18578v1 · relevance 0.16

- **In one sentence**: The paper studies how the Laguerre-cell graph Laplacian arising from semi-discrete optimal transport converges, in spectrum and in parameter derivatives, to the linearised Monge–Ampère Neumann operator as the discrete targets approach a continuum, including a modified limit for separated target components.
- **In plain words**: The paper looks at a way of moving a continuous pile of material (a source density) onto a set of discrete target points, and asks what happens to the mathematical structure behind that process as the points become a smooth continuum. The authors show that a matrix built from the process, and its eigenvalues, settle down to the corresponding objects for the continuous problem. When the target splits into separate pieces, an extra term appears at the boundary between them. Experiments on a 2D gravity-type Monge–Ampère model are used to illustrate the results.
- **Why it matters**: Convergence results of this kind tell us when discrete computations can be trusted as approximations of continuum theory, which matters for numerical solvers and sensitivity analysis. The text does not indicate applications beyond the illustrative 2D experiments, so wider impact is uncertain.
- **Background needed**: - Optimal transport: finding the cheapest way to rearrange one distribution of mass into another.
- Semi-discrete transport: the source is continuous while the target is a finite set of points.
- Laguerre cells: the regions of space assigned to each target point under the transport map.
- Graph Laplacian: a matrix encoding how neighbouring cells are connected; its eigenvalues describe its spectrum.
- Monge–Ampère equation: a nonlinear PDE that characterises optimal transport maps.
- Neumann operator: a linear operator with no-flux boundary conditions, here the linearisation of the Monge–Ampère equation.
- Convergence of spectra: whether the eigenvalues of discrete matrices approach those of the continuum operator. · level: research-level

<details><summary>Original abstract</summary>

In semi-discrete optimal transport, the negative Hessian of the Kantorovich functional is a weighted graph Laplacian on the Laguerre cells. For regular limiting transport, solutions and spectra of the mass-normalised Laplacian converge to those of the linearised Monge--Amp\`ere Neumann operator as the discrete targets converge. For $C^1$ families of target densities, the limiting potential is $C^1$ into $L^2$, and the discrete parameter derivatives of potentials and averaged observations converge to their continuum limits. For transport onto separated target components, the limit energy gains an interface term weighted by the source density divided by the jump size. Experiments in 2D Monge--Amp\`ere gravity illustrate the theory.

</details>

## Statistics theory

### [Population Gradient Equilibrium under Distribution Drift](https://arxiv.org/abs/2612.17612)
*Jiawei Ge, Ryan J. Tibshirani* · `stat.ML` · arXiv:2612.17612v1 · relevance 0.09

- **In one sentence**: The paper studies deployment-time population gradient equilibrium under distribution drift, comparing checkpoint sampling from constant-step online gradient descent with rolling-window batch refitting, with exact decompositions, restorativity conditions for logistic, quantile and squared losses, and experiments on conformal prediction and group debiasing.
- **In plain words**: Models are often trained on past data and then used on new data whose pattern may have shifted, so a model can end up biased or miscalibrated at the moment it is used. The paper compares two ways to pick a model for deployment: saving one of the intermediate states of a model that is updated step by step over time, or refitting a model on a recent window of data. It gives exact formulas for the error each method leaves at deployment and conditions under which that error stays under control.
- **Why it matters**: Balancing errors over past observations does not by itself guarantee good predictions on the next case, and this work addresses that gap directly. The text reports a memory-versus-adaptation tradeoff and shows that gradient balance and prediction risk can favor different choices, which is useful for practitioners choosing how much history to keep. Its broader relevance to online learning and calibration is my inference from the abstract rather than something the text establishes in detail.
- **Background needed**: - Gradient: the direction and size of the error signal a model uses to improve; "gradient equilibrium" means its average over time goes to zero.
- Online gradient descent: a procedure that updates a model's parameters one observation at a time.
- Distribution drift: the gradual change over time in how the data are generated.
- Calibration: whether predicted probabilities match observed frequencies.
- Loss functions: logistic, quantile and squared losses are standard ways to score prediction errors.
- Generalized linear models: a broad class of regression models that includes logistic regression.
- Conformal prediction and group debiasing: the two experimental settings used to test the methods. · level: research-level

<details><summary>Original abstract</summary>

Gradient equilibrium means that the average loss gradient along an online sequence converges to zero, yielding interpretable guarantees on bias and calibration. However, balance over past observations need not translate into accurate predictions at the next time step. Distribution drift can leave a predictor systematically biased or miscalibrated when it is deployed. We study two routes to deployment-time population gradient equilibrium. One route draws an iterate from a trajectory of constant-step online gradient descent (GD), a procedure we call GD checkpoint sampling. The other, rolling batch optimization, fits a model on a recent window of observations. We evaluate both methods on the next observation, which may depend on the training history. For checkpoint sampling, an exact finite-time identity separates the expected deployment gradient into an endpoint term, measuring net movement of the online iterates, and a mismatch term, comparing the fields driving the updates with the deployment time field. We propose weak and strong population restorative conditions that control the endpoint contribution and give sufficient conditions for strong restorativity under logistic, quantile, and squared losses. The rolling batch identity separates the empirical residual, an estimation term, and field mismatch. We bound the estimation term under temporal dependence and derive exact mismatch formulas for both deployment rules under all three losses. For canonical generalized linear models, averaging checkpoint means preserves the residual moments without checkpoint randomization and does not increase loss when the loss is convex in the predicted mean. Experiments on conformal prediction and group debiasing characterize the memory--adaptation tradeoff, show that gradient balance and prediction risk can favor different choices, and illustrate loss reduction through mean averaging.

</details>

### [Direct and Indirect Effects of Stochastic Interventions under Unmeasured Confounding](https://arxiv.org/abs/2612.18353)
*Yang Bai, Baoluo Sun, Yifan Cui* · `stat.ME` · arXiv:2612.18353v1 · relevance 0.06

- **In one sentence**: Proximal identification, influence-function, and cross-fitted debiased machine learning results for total, direct, and indirect effects of stochastic (dose-type) treatment interventions with mediators under unmeasured confounding, using observed proxy variables.
- **In plain words**: The paper studies how to estimate the effect of changing a continuous treatment, such as a dose, when hidden factors affect both the treatment and the outcome. It separates the total effect into a part that goes through a mediator (an intermediate variable on the causal path) and a part that does not. The authors use observed "proxy" variables that stand in for the hidden factors, and they build estimators that the text says are asymptotically normal under stated conditions and were tested in simulations and on Job Corps data.
- **Why it matters**: Many policy and medical questions involve continuous doses and hidden confounding, so a method that handles both while splitting effects into direct and indirect parts could be useful. The text does not report how the methods compare with existing approaches in practice, so its practical reach is not yet clear from this summary alone.
- **Background needed**: - Causal effect: how an outcome would change if a treatment were set differently, as opposed to merely correlated with it.
- Unmeasured confounding: a hidden common cause of treatment and outcome that biases naive comparisons.
- Proxy variables: observed measurements linked to hidden factors, used to recover causal effects.
- Stochastic intervention: a rule that assigns treatment randomly according to a distribution, rather than a fixed value.
- Mediation: splitting a total effect into a direct path and a path through an intermediate variable.
- Influence function and semiparametric efficiency: tools for judging how precisely a quantity can be estimated.
- Debiased machine learning with cross-fitting: using flexible machine learning models while correcting their bias and splitting data to avoid overfitting.
- Root-n consistency: estimates that converge at the usual rate of 1 over the square root of sample size. · level: research-level

<details><summary>Original abstract</summary>

Stochastic interventions offer a flexible framework for evaluating changes in continuous treatment assignment, but unmeasured confounding complicates identifying their total, direct, and indirect effects. We develop proximal frameworks for population intervention effects and their mediation decompositions under stochastic treatment policies that may depend on the natural treatment and baseline covariates. This policy class includes deterministic modified treatment policies, randomized modifications, and uniform dose assignment targeting the average of the dose-response curve over a prespecified interval. Our frameworks accommodate unmeasured confounding of the treatment-outcome, treatment-mediator, and mediator-outcome relationships through observed confounding proxies. Under suitable identifying assumptions, we establish outcome regression, weighting, and doubly robust identification representations under bridge-existence conditions, without imposing completeness or uniqueness of bridge solutions. Furthermore, we derive influence functions and establish sufficient conditions for semiparametric efficiency. We construct cross-fitted proximal debiased machine learning estimators and establish joint $\sqrt{n}$-consistency and asymptotic normality for the total, direct, and indirect effects under projected product-rate conditions. These conditions can hold even when both bridge estimators converge at rates slower than $n^{-1/4}$. We develop regularized minimax bridge estimation and provide sufficient source conditions for the required convergence rates. We evaluate our estimators in simulations and illustrate their use with Job Corps data.

</details>

## Statistical methods and applications

### [Deep Learning and Causal Inference in Preclinical Drug Discovery: From Prediction to Causal Evidence](https://arxiv.org/abs/2612.17861)
*Siddhesh Kulkarni, Carter Allen, Miles Xi et al.* · `stat.ME` · arXiv:2612.17861v1 · relevance 0.16

- **In one sentence**: A critical narrative review arguing that deep learning models in preclinical drug discovery should be judged by causal questions (estimands, identification assumptions, validation) rather than predictive accuracy alone, drawing on a purposive, non-systematic sample of eight studies and benchmarks.
- **In plain words**: This paper looks at how computer models based on deep learning are used in early drug research, such as predicting how cells or animals will respond to a treatment. The authors argue that predicting an outcome is not the same as showing that a treatment causes it, and that the two need to be separated. They offer a framework that starts from the scientific question and the experiment design, then checks the assumptions needed for a causal claim and how the model is validated.
- **Why it matters**: Drug discovery teams increasingly rely on AI predictions to choose experiments, so mistaking a good prediction for a proven cause could waste effort or mislead decisions. The paper is a position and review piece rather than a new empirical result, and its evidence base is an illustrative sample, not a systematic survey.
- **Background needed**: - Prediction vs. causation: a model can forecast an outcome well without showing that changing one factor would change the result.
- Deep learning: a family of flexible, multi-layer neural network models that can capture complex nonlinear patterns.
- Preclinical research: laboratory and animal studies that come before human clinical trials.
- Causal inference: formal methods for estimating the effect of an intervention, which depend on explicit assumptions.
- Estimand: a precise statement of the quantity a study aims to measure (for example, the effect of a specific dose in a specific population).
- Single-cell perturbation experiments: measuring how individual cells respond when genes or drugs are altered.
- Dose-response modeling: describing how the size of an effect changes with the amount of a drug given.
- Biological knowledge graph: a network of linked biological facts (genes, proteins, pathways) used to support reasoning. · level: intermediate

<details><summary>Original abstract</summary>

Introduction: Deep learning is increasingly used in preclinical research, yet predicting a phenotype, forecasting a perturbation response, estimating an intervention effect, and identifying a biological mechanism are distinct scientific tasks. Areas covered: This critical narrative review introduces causal inference concepts and examines deep learning, causal representations, single-cell perturbation experiments, dose-response modeling, and biological knowledge graphs. An illustrative purposive assessment of eight studies and methodological benchmarks informs an estimand-first framework linking scientific questions, experimental design, identification assumptions, model comparisons, and validation. The evidence sample is not a systematic literature search or a validated scoring instrument. Expert opinion: Deep learning can support nonlinear modeling and prediction across biological contexts, but predictive performance does not establish causal identification. Model choice should depend on the intended experimental decision, credible alternatives, and evidence appropriate to the claim. Independent biological validation, uncertainty assessment, and prospective comparisons of model-guided interventions are priorities for translating predictive advances into reliable preclinical decisions.

</details>

### [SPIFFY-MCMC: Speed-Partitioned InFerence with Fidelity laYers for MCMC](https://arxiv.org/abs/2612.17898)
*Haoyu Sang, Harini Venkatesan, Christian R. Shelton et al.* · `cs.AI` · arXiv:2612.17898v1 · relevance 0.14

- **In one sentence**: SPIFFY-MCMC combines multi-fidelity approximations with fast-slow variable partitioning in MCMC sampling, and reports outperforming both component approaches on Gaussian process regression, cosmology, and seismology problems, with convergence rates and a cost-optimal oversampling schedule.
- **In plain words**: This paper is about a faster way to draw random samples from complicated probability distributions, the kind that come up when scientists fit models to data. The authors combine two existing speed-up ideas: using cheap, rough versions of the model, and splitting the unknowns into quick-to-update and slow-to-update groups. They report that the combined method beats each idea used alone on a regression test and on two science problems, cosmology and seismology.
- **Why it matters**: Sampling speed is a practical bottleneck in Bayesian inference across many scientific fields, so a method that reliably beats its predecessors could save considerable computing time. The text supports the claims only at the level of experiments and proofs it describes; how broadly it generalizes beyond these three test settings is not shown in the text provided.
- **Background needed**: - MCMC (Markov chain Monte Carlo): a procedure that generates a long chain of random samples whose long-run frequencies match a target probability distribution, used when the distribution cannot be computed directly.
- Mixing: how quickly a chain moves across the space of possible values and gives fresh, less correlated samples. Faster mixing means fewer steps are needed.
- Forward model: the computer simulation that maps unknown parameters to predicted data; running it is usually the expensive step.
- Multi-fidelity methods: use cheaper, approximate versions of the forward model for most steps, and the accurate model less often.
- Fast-slow partitioning: splitting parameters into groups where some can be updated without running the expensive model ("nuisance" parameters, which are needed for the fit but not of primary interest).
- Gaussian process regression: a flexible statistical method for predicting a smooth function from data, used here as a test case.
- Convergence rate and oversampling schedule: theoretical statements about how fast the sampler approaches the correct distribution and how many extra fast-parameter updates to do per slow step. · level: research-level

<details><summary>Original abstract</summary>

Markov chain Monte Carlo (MCMC) methods are widely used to draw samples from complex probability distributions when direct analytical solutions are infeasible. Multi-fidelity MCMC methods accelerate inference by exploiting cheap, low fidelity approximations to more quickly explore the sample space. Fast-slow methods accelerate inference by partitioning variables into slow and fast sets, exploiting the fact that updates to the fast parameters are computationally faster. Treating both fidelity levels and fast-slow parameters as exploitable resources, we introduce SPIFFY-MCMC, which gets the best of both worlds: It inherits the mixing gains of multi-fidelity approximation while also exploiting the low marginal cost of forward-model-free nuisance parameters. Experimental results show that SPIFFY-MCMC outperforms both of these approaches across Gaussian process regression and two different scientific domains: cosmology and seismology. We also prove rigorous theoretical guarantees including convergence rates and a cost-optimal oversampling schedule that motivates the power-law used in practice.

</details>

## AI industry news

### [Claude users’ biggest request is AI safety](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/)
*Anthony Ha* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: Anthropic reports results from a survey of 490,074 users of its Claude chatbot and Claude Code tools on how AI has affected their lives and what they want from the company, with AI safety named as their top request.
- **In plain words**: The AI company Anthropic asked about half a million people who use its Claude chatbot and coding tool how AI has changed their lives and what they want from the company. According to the article, the most common request was for AI safety. The text is short, so it gives no further detail on how the answers were gathered or broken down.
- **Why it matters**: It offers a rare look at what a large group of real users want from an AI company, which may matter for how such firms set priorities. The article is a short summary, so it is unclear how representative these users are of the wider public.
- **Background needed**: - Claude is a chatbot and Claude Code is a related tool for writing software, both made by Anthropic.
- "AI safety" broadly means work to keep AI systems from causing harm, such as errors, misuse, or unsafe behavior. The article does not define what users meant by it.
- The article is a brief company-reported news item; the text does not describe the survey questions, method, or response rate.
- Results of a survey run by the company itself may reflect its own framing and sample of users. · level: introductory

<details><summary>Original abstract</summary>

Anthropic asked 490,074 Claude and Claude Code users about how AI has affected their lives and what they want from the company.

</details>

### [In 2027, Apple could launch smart glasses and so many iPhones](https://techcrunch.com/2026/12/13/next-year-apple-could-launch-smart-glasses-and-so-many-iphones/)
*Anthony Ha* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: A news piece reporting that Apple is expected to release a range of new products, including smart glasses and several iPhone models, around 2027, the iPhone's 20th anniversary.
- **In plain words**: This article is about Apple's plans for 2027. It says the company will mark 20 years of the iPhone with a large set of new products, and it names smart glasses and several iPhones among them. The text is only a short headline-style summary, so it gives no details on specifications, prices, or dates.
- **Why it matters**: It matters mainly as a signal of where a major consumer-electronics company may be heading, especially toward wearable devices. The source is very thin, so treat the product plans as unconfirmed until more reporting is available.
- **Background needed**: - The iPhone was first released in 2007, so a 20-year anniversary falls around 2027.
- Smart glasses are eyewear with built-in computing, cameras, or displays that can show information or respond to voice.
- Companies often reveal product plans through supply-chain reports or analyst forecasts, which can change before release.
- The article's text is a single sentence and offers no sourcing, so its claims are preliminary. · level: introductory

<details><summary>Original abstract</summary>

Apple will mark the 20-year anniversary of the iPhone with a barrage of new products.

</details>

### [Google may have paused its work with data labeling startup Mercor](https://techcrunch.com/2026/12/12/google-may-have-paused-its-work-with-data-labeling-startup-mercor/)
*Anthony Ha* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.05

- **In one sentence**: A news item reporting that Google may have paused its work with data-labeling startup Mercor, with the article noting the move is ostensibly unrelated to accusations about Mercor's business in China.
- **In plain words**: This short news item says Google may have stopped working with Mercor, a startup that supplies people to label data, which is the job of tagging examples so AI systems can learn from them. The article says the pause appears to be unrelated to accusations about Mercor's business in China. The text is brief and does not give details of what was alleged or why Google paused the work.
- **Why it matters**: Companies that supply labeled training data are a key, often hidden, part of the AI industry, so changes in these relationships can matter to AI developers and to the firms they hire. The text does not say more than this, so its wider significance is unclear.
- **Background needed**: - Data labeling: people tag images, text, or other examples (for instance, marking what is in a photo) so AI models can learn from them.
- Mercor: a startup that supplies workers and services for this kind of AI data work, according to general knowledge; the text itself does not describe its services.
- "May have paused": the report is tentative, so the pause is not confirmed by the text.
- Accusations about Mercor's business in China: the article mentions these but does not describe them, so treat them as unverified context.
- The article is thin; for full details, check the original reporting. · level: introductory

<details><summary>Original abstract</summary>

The news is ostensibly unrelated to accusations about Mercor's business in China.

</details>

### [Google engineer resigns over ‘reckless pace of AI development’](https://techcrunch.com/2026/12/10/google-engineer-resigns-over-reckless-pace-of-ai-development/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.04

- **In one sentence**: A news item reports that Google engineer Jeff Klingner resigned publicly after 14 years, citing the company's change of stance on AI weapons and what he called a "reckless pace of AI development."
- **In plain words**: A long-serving Google software engineer, Jeff Klingner, has quit and said so publicly. He points to the company moving away from its earlier position against building AI for weapons, and to how fast it is developing AI, which he describes as reckless. The text is a short item and gives only his stated reasons, not the company's response or further details.
- **Why it matters**: It is a sign of internal disagreement at a major AI company about military uses and development speed. The text is too brief to show how widespread such views are or what effect the resignation will have.
- **Background needed**: - Google is a large technology company that develops AI systems.
- Companies have made public commitments on AI use, including limits on weapons; a change to such a stance can be a major policy shift.
- Engineers sometimes resign publicly to protest company decisions, which can draw attention to internal debates.
- "Reckless pace" is the engineer's own characterization, not an established finding.
- The article gives no details on the specific policy change, the company's reply, or the engineer's full statement. · level: introductory

<details><summary>Original abstract</summary>

After 14 years at Google, engineer Jeff Klingner has publicly resigned over the firm's break with its stance on building AI weapons and its "reckless pace of AI development."

</details>

### [Sex, drugs, and security clearances: The trouble with nationalizing AI](https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.04

- **In one sentence**: A news piece reporting that U.S. officials are exploring "soft nationalization" of AI, and that foreign citizenship, drug use, and unconventional lifestyles could complicate security clearances for some top frontier AI researchers.
- **In plain words**: U.S. officials are considering a looser form of government control over advanced AI work, sometimes called "soft nationalization." The article says that some of the most in-demand AI researchers in Silicon Valley could have trouble getting the security clearances such work would require, because of factors like foreign citizenship, drug use, or unconventional lifestyles. The text is a short summary and does not give details of the proposals or how many researchers are affected.
- **Why it matters**: It touches on how governments might get involved in frontier AI development and on whether the people doing that work could pass the vetting that involvement would demand. The text does not show how far these ideas have advanced, so its practical weight is uncertain.
- **Background needed**: - "Frontier AI" refers to the most advanced, large-scale AI systems and the labs that build them.
- "Nationalization" means government taking control of an industry or asset; "soft nationalization" is a looser version, presumably involving government oversight, partnerships, or requirements rather than outright ownership. The article does not define it further.
- A "security clearance" is a government background check and approval that lets a person access sensitive or classified information.
- Clearance decisions typically weigh factors such as foreign ties, drug use, and personal conduct.
- Silicon Valley is the California tech hub where many AI companies are based. · level: introductory

<details><summary>Original abstract</summary>

U.S. officials are exploring “soft nationalization” of AI, but foreign citizenship, drug use, and unconventional lifestyles could complicate security clearances for some of Silicon Valley’s most sought-after frontier AI researchers.

</details>

## Model architectures and training

### [Starved by Attention: Mitigating Silent Expert Death in Sparse MoEs via Transient Language-Modeling Auxiliary Loss](https://arxiv.org/abs/2612.17604)
*Hongye Jin, Linwei Li, Xiaotian Han et al.* · `cs.LG` · arXiv:2612.17604v1 · relevance 0.33

- **In one sentence**: The paper names a failure mode in sparse mixture-of-experts language models, where early-layer routed-expert banks become functionally dead during pretraining, and proposes LLAL, a temporary next-token loss on the first MoE layer that is removed after the early training window.
- **In plain words**: Some large AI language models split their work among many small "expert" sub-networks, and the paper reports that in some cases a whole group of these experts in the lower layers stops doing useful work during training, even though the overall training loss looks normal. The authors propose a fix: for a short time at the start of training, they attach an extra prediction objective to the first such layer, then remove it. According to the text, this improves measured efficiency and downstream accuracy at scales up to 180B parameters, at a small extra training cost.
- **Why it matters**: It points to a hidden way that training can look healthy while parts of a model go unused, which matters for anyone building or auditing large models. The text attributes the cause to attention starvation combined with Pre-Norm gradient dilution, supported by gradient analyses and sliding-window attention probes; how broadly this holds across other architectures is not established in the text.
- **Background needed**: - Language model: a neural network trained to predict the next token (word or word-piece) in text.
- Mixture-of-experts (MoE): a model where a router sends each input to a few specialized sub-networks ("experts") out of many, so only part of the model runs per token.
- Routed experts and router load balance: how evenly the router spreads inputs across experts; a collapsed expert receives little or no traffic.
- Pretraining: the large initial training run on raw text, before any task-specific tuning.
- Auxiliary loss: an extra training objective added alongside the main one to shape learning.
- Attention: the mechanism letting tokens look at other tokens in the sequence.
- Pre-Norm: a layer arrangement that normalizes inputs before each sublayer; gradient dilution refers to learning signals weakening as they pass back through layers.
- FLOPs: a count of arithmetic operations, used as a measure of compute cost.
- Scaling law: a fitted curve relating model size or compute to performance. · level: research-level
- Matched keywords: attention, scaling law, pretraining

<details><summary>Original abstract</summary>

Sparse mixture-of-experts (MoE) language models can lose functional use of entire lower-layer routed-expert banks during pretraining behind smooth loss curves and balanced steady-state routing---a failure mode we call silent expert death. Observing that these collapsed early layers receive severely weakened learning signals after a brief initial window, we introduce Language Modeling Loss as an Auxiliary Loss (LLAL), which attaches a temporary next-token prediction loss---reusing the primary output head---to the first MoE layer at the start of training and removes it entirely thereafter. Adding less than 0.4% extra training FLOPs at scale and zero permanent parameters or inference cost, LLAL yields a $1.20\times$ improvement in computation efficiency according to our fitted scaling law, consistently improves downstream accuracy up to 180B parameters, and also significantly improves router load balance without targeting routing directly. We trace both silent expert death and LLAL's effectiveness to attention starvation coupled with Pre-Norm gradient dilution---a mechanism confirmed by sublayer gradient dissections and temporary narrow sliding-window attention probes.

</details>

### [Gordian: Cutting the Knot to Upcycle Transformers into Position-Free Long-Context Hybrids](https://arxiv.org/abs/2612.18111)
*Vansh Bhatia, Mehdi Rezagholizadeh, Aref Jafari et al.* · `cs.CL` · arXiv:2612.18111v1 · relevance 0.29

- **In one sentence**: Gordian removes rotary positional embeddings (RoPE) from a pretrained transformer while distilling it into a hybrid model that mixes linear-attention or state-space layers with a few softmax-attention layers, and reports results on long-context length generalization.
- **In plain words**: Language models normally track word order using a positional scheme (RoPE), and that scheme stops working reliably beyond the text lengths the model was trained on. This paper describes a way to convert an existing transformer into a faster hybrid model and drop that positional scheme during the conversion, without retraining from scratch. The authors report that the timing of removing it matters, and that two fixes, a memory floor and an attention temperature setting, help the hybrid handle much longer inputs.
- **Why it matters**: Cheaper hybrid models that stay accurate on very long inputs and need far less memory for their cache would matter for long-document and long-running tasks. The abstract gives specific comparisons (22 of 24 cells within 3 points, parity or better at 256k, 3x faster decoding with 3% of the KV cache), but these are the authors' own claims from the abstract alone, and I have not checked the full experiments.
- **Background needed**: - Transformer: a neural network that processes text using attention, where each token looks at other tokens.
- Positional encoding: a way of telling the model where each word sits in a sequence; RoPE is one common method.
- NoPE: a model with no positional encoding at all.
- Linear attention / state-space layers: cheaper layers that summarize history in a fixed-size memory instead of storing everything.
- Hybrid model: a mix of these cheaper layers with a few full attention layers.
- Upcycling / distillation: building a new model from a trained one by copying and adjusting its knowledge, rather than training from scratch.
- KV cache: the stored memory of past tokens that a model reuses while generating text; smaller means less memory use.
- Trained length: the longest input length the model saw during training; performance often degrades beyond it. · level: research-level
- Matched keywords: transformer, attention, pretraining, distillation

<details><summary>Original abstract</summary>

Hybrid language models interleave linear-attention or state-space layers with a few softmax-attention layers. Because the recurrent layers encode token order, hybrids pretrained from scratch can drop positional encodings, but the cheap route to a hybrid, upcycling a pretrained transformer, inherits the teacher's rotary embeddings (RoPE) and their limit at the trained length. Gordian removes RoPE during upcycling, with no pretraining, once two things are right. Timing: removed late in distillation, RoPE costs 7.3 points that the model never recovers; removed on random steps early, it costs little. Memory: past the trained window the hybrid fails not in attention but in the linear layers that now carry position, which keep more history than they saw in training; a training-free memory floor and attention temperature correct this, and CARVE places the attention layers. On eight hybrids from four base models, our NoLo models stay within 3 points of their RoPE twins inside the trained window in 22 of 24 cells and match or beat them at 256k, four times the trained length, while decoding 3x faster than the dense base with 3% of its KV cache. On natively pretrained Qwen3.5, NoPE leads its RoPE twin at 2B and is level at 4B except at 128k; pretrained from scratch, it also beats RoPE. (Code and models will be released soon.)

</details>

## Machine learning theory

### [Heterodyne Is All You Need: Optimal and Robust Single-Copy Non-Adaptive Gaussian State Learning](https://arxiv.org/abs/2612.18669)
*Bo-Syun Pan, Zhihan Zhang, Senrui Chen et al.* · `quant-ph` · arXiv:2612.18669v1 · relevance 0.23

- **In one sentence**: For n ≥ 2 bosonic modes, heterodyne detection is shown to be sample-optimal among single-copy, non-adaptive Gaussian measurements for pure-state tomography, mixed-state tomography, and nearest-pure-state learning, with the mixed-state copy complexity scaling as Θ(n³E²/ε²) versus E/ε² in the single-mode case.
- **In plain words**: This paper studies how many measurements are needed to figure out an unknown quantum light state made of several connected light modes, such as the states produced by lasers and squeezers. The authors show that one standard measurement method, called heterodyne detection, is as efficient as possible for several learning tasks when the measurements are done one copy at a time and without adjusting later steps based on earlier results. They also find that the number of copies needed for mixed states grows with the energy and number of modes in a way that changes sharply between one mode and two or more.
- **Why it matters**: Gaussian states are the workhorse model for bosonic quantum technologies, so knowing the best achievable sample cost for simple, experimentally practical measurements gives a concrete benchmark. The reported jump from linear energy dependence in one mode to quadratic dependence for several modes is the notable result, though the text alone does not show how this will affect experiments.
- **Background needed**: - Gaussian state: a common quantum state of light or bosonic systems whose statistics are fully described by a mean and a covariance matrix.
- Mode: an independent channel or degree of freedom in which light can carry quantum information.
- Heterodyne detection: a measurement that mixes the signal with a reference beam to record both quadratures of the light at once.
- Single-copy, non-adaptive measurement: each copy of the state is measured separately, and the measurement choice does not depend on earlier outcomes.
- Sample complexity: how many copies of the unknown state are needed to learn it to a given accuracy.
- Trace distance: a standard measure of how different two quantum states are, with ε the target accuracy.
- Covariance and energy: the covariance matrix's largest eigenvalue bound E acts as a measure of how much energy the state carries. · level: research-level
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

Gaussian states are ubiquitous models of bosonic systems and central resources for quantum technologies, making their efficient characterization an important task. Non-adaptive Gaussian measurements simplify implementation by avoiding feedback, but their optimal sample complexity remains unresolved for multimode systems. Here we show that, for $n\geq 2$ modes, heterodyne detection achieves optimal sample complexity for three Gaussian state learning tasks among all single-copy, non-adaptive Gaussian measurements: pure-state tomography, mixed-state tomography, and learning the nearest pure state of a mixed Gaussian input. Surprisingly, for learning $n$-mode mixed Gaussian states with covariance $\|\Sigma\|_{\mathrm{op}} \leq E$ to $\varepsilon$ trace-distance accuracy, the optimal number of copies transitions from $\widetilde{\Theta}(E/\varepsilon^{2})$ for $n=1$ to $\Theta(n^{3}E^{2}/\varepsilon^{2})$ for $n\geq2$; thus the energy dependence is linear only in the single-mode case. Our protocols expand the toolkit of experimentally accessible methods for bosonic-state learning, while our lower bounds provide a benchmark for assessing the benefits of more demanding measurement schemes.

</details>

### [Resolvent-Preconditioned Conformal Prediction for DeepONet Surrogates of Stochastic Partial Differential Equations under Distribution Shift](https://arxiv.org/abs/2612.18771)
*Huy Hoang Le, Kim-Anh Nguyen, Guang Lin* · `cs.LG` · arXiv:2612.18771v1 · relevance 0.21

- **In one sentence**: A physics-residual conformal prediction framework for DeepONet surrogates of stochastic PDEs that uses a Poisson-resolvent preconditioning step, a moment-decoupled DeepONet, and last-layer Laplace variance to target calibrated coverage under distribution shift.
- **In plain words**: The paper is about building fast stand-in models for equations that describe physical systems with randomness, such as groundwater or heat flow, and attaching honest error bars to their predictions even when the test conditions differ from training. The authors use the equation's own residual, rescaled by a known smoothing operator, to estimate how wrong the stand-in is, so they do not need true answers for the new conditions. Their reported benchmark results say the error bars keep close to the promised coverage where standard methods fail, though the text also lists cases where the method has limits.
- **Why it matters**: Reliable uncertainty bounds for learned surrogate models matter when those models are used in place of expensive simulations under changing conditions. The work connects conformal prediction, operator learning, and Bayesian uncertainty, but the summary provided gives only the abstract, so the strength of the evidence beyond the stated benchmarks is unclear.
- **Background needed**: - Surrogate model: a fast learned approximation of a slow physics simulator.
- Partial differential equation (PDE): an equation relating a quantity to its rates of change over space; "stochastic" means some inputs are random.
- DeepONet: a neural network that learns a mapping from input functions (such as forcing terms) to solution functions.
- Conformal prediction: a method that wraps any predictor with error bands whose coverage is guaranteed under exchangeability, meaning the test data resemble the calibration data.
- Distribution shift: when test conditions differ from training conditions, which can break those guarantees.
- Residual: how far a proposed solution is from satisfying the equation.
- Poisson resolvent and discrete sine transform: a mathematical smoothing operator and a fast frequency-based tool used to convert residuals into estimates of solution error.
- Energy norm: a measure of error size tied to the equation's natural energy.
- Laplace approximation: a Bayesian technique that estimates uncertainty around a trained network's final layer.
- Winkler score: a score that rewards narrow intervals and penalizes misses. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

We propose a physics-residual conformal prediction framework for Deep Operator Network (DeepONet) surrogates of stochastic partial differential equations under distribution shift. Data-driven conformal wrappers lose coverage when shifted errors exceed training-range cutoffs, whereas raw residuals amplify high-frequency oscillations and mix forcing with bias. Assuming known forcing metadata, we precondition equation residuals with a constant-coefficient Poisson resolvent via the discrete sine transform, integrating twice spatially to track solution error in energy space without out-of-distribution solution labels at deployment. Pairing this resolvent with a moment-decoupled DeepONet and last-layer Laplace variance separates aleatoric scatter from epistemic error without ensembles, while optional weak-form Galerkin updates refine sparse-sensor predictions. We prove two-sided energy equivalence for elliptic diffusion, bound reconstruction and nonlinear perturbations, and establish finite-width bands, finite-sample marginal validity for unweighted exchangeable calibration, and drift-dependent bounds for similarity-weighted calibration under explicit assumptions. Across elliptic, cubic, two-dimensional, geological (20-seed confidence intervals), and 5-seed parabolic benchmarks, the proposed DeepONet configurations maintain near-nominal to conservative field-level coverage where standard conformal baselines collapse. On one-dimensional linear diffusion, they achieve up to 3.5-fold lower Winkler scores than coverage-compliant baselines. Five-seed ablations also identify limits under extreme sensor aliasing, forcing misspecification, and aggressive posterior contraction.

</details>

## Large language models

### [FitKV: Fitting the KV Cache Budget to Each Inputfor Long Context Inference](https://arxiv.org/abs/2612.17470)
*Paul Trust* · `cs.CL` · arXiv:2612.17470v1 · relevance 0.20

- **In one sentence**: FitKV sets a per-input KV cache budget, without training, from how much the final prompt queries agree on where to attend, and reports it matches or beats fixed-budget eviction on long-context QA and other tasks.
- **In plain words**: Large language models store a memory of every word in a long prompt, and that memory takes up a lot of space. A common trick is to throw away part of it, but most methods keep the same amount for every input regardless of how much each one needs. This paper proposes FitKV, which chooses how much memory to keep for each prompt by checking how much the model's final questions agree about which parts of the prompt matter.
- **Why it matters**: Long prompts are costly to run, so trimming memory without losing accuracy matters for cheaper inference. The authors also report that their gains seem to come from keeping a larger cache rather than from smarter allocation, and that their agreement signal does not track how much an input needs, which limits how much the method's reasoning can be trusted.
- **Background needed**: - Transformer language models keep a key-value (KV) cache: stored internal vectors for each prompt token, reused while generating text.
- For long prompts this cache dominates memory use.
- "Eviction" methods delete some cached tokens to save memory; a "budget" is how many tokens are kept.
- Fixed-budget methods keep the same number of tokens for every input.
- Benchmarks named in the text (NarrativeQA, HotpotQA, TREC, PassageRetrieval) are long-context tasks such as reading-comprehension question answering and classification.
- Results are reported as accuracy points relative to a full, uncompressed cache. · level: research-level

<details><summary>Original abstract</summary>

The key value (KV) cache of a large language model (LLM) dominates memory in long context inference. Eviction methods shrink it by keeping the same number of tokens for every input, although how much an input needs varies widely. We ask whether this budget can be set per input without training, and propose FitKV, which reads how strongly the final prompt queries agree on where to attend and sets a budget between a user given minimum and the full prompt. On ten long context datasets, from NarrativeQA and HotpotQA to TREC and PassageRetrieval, FitKV improves on the best fixed budget baseline in ten of twelve settings, and with a minimum of 128 tokens it stays within 0.6 points of the full cache on question answering with Qwen2.5 models, where the best baseline loses 4 to 7 points. The budgets that FitKV assigned show why: it keeps 65 to 87% of the prompt, and a fixed budget of 2,048 tokens comes within 0.5 points of its accuracy, so the gain reflects a larger cache and not a better allocation. The agreement signal varies little between inputs and does not track the cache that an input needs. Code is available at https://github.com/paultrust26/FitKV.

</details>

### [CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications](https://arxiv.org/abs/2612.18082)
*CAMEL-AI. org, Guohao Li, Wendong Fan et al.* · `cs.CL` · arXiv:2612.18082v1 · relevance 0.13

- **In one sentence**: Introduces CAMEL, an open-source multi-agent framework built around evolvability, scalability, statefulness, and code-as-prompt, aimed at studying how agent systems scale.
- **In plain words**: This paper describes CAMEL, a software toolkit for building systems where many AI programs (agents) work together on tasks. The authors' goal is to create research infrastructure for studying whether such systems become more capable as you add more agents, environments, and evolution steps. They report testing the framework on more than 30 benchmarks and applications across several domains, and say it is open-source with over 18,000 GitHub stars.</plain>
<parameter name="why">Multi-agent setups are an active area for handling complex tasks, so a shared, reusable framework could help researchers compare results. The text only states the authors' hypothesis about scaling laws; it does not show that such laws were found, so the scientific claim remains untested here.</why>
<parameter name="background">- An "agent" is an AI program that can take actions, such as writing code or using tools, toward a goal.
- A "multi-agent system" has several such agents interacting with each other.
- "Scaling laws" are patterns describing how performance changes as size or quantity grows.
- A "benchmark" is a standardized test used to compare systems.
- "Open-source" means the code is publicly available for anyone to use or modify.
- "Code-as-prompt" likely means writing instructions as code; the text does not explain this in detail.</plain>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

While research on multi-agent systems has shown their potential to handle increasingly complex tasks, we aim to provide a research infrastructure for finding the scaling laws of agents, which we hypothesize emerge from scaling the number of agents, environments, and evolution. Guided by this, we propose CAMEL, a multi-agent framework built on four core principles: evolvability, scalability, statefulness, and code-as-prompt. It provides a suite of plug-and-play modular components, with interfaces designed for both autonomous coding agents and human developers. We empirically evaluate the framework on 30+ benchmarks and applications across several domains, demonstrating its generality and effectiveness. CAMEL is open-sourced under the Apache-2.0 license and has received over 18,000 stars and 2,200 forks.

</details>

## Computer vision

### [LesionCompass: Probing Location Understanding in Text-Prompted 3D Medical Models](https://arxiv.org/abs/2612.18862)
*Th\'eo Danielou, Antoine Saporta, Pierre Manceron et al.* · `cs.CV` · arXiv:2612.18862v1 · relevance 0.12

- **In one sentence**: LesionCompass builds location-sensitive text prompts from lesion segmentation datasets to test whether text-prompted 3D medical segmentation and vision-language models actually use the stated anatomical location, releasing the LesionLoc-BodyCT benchmark for CT scans.
- **In plain words**: Some AI tools for medical scans can be told in plain language what to find, such as "the lesion in the liver." This paper checks whether these tools really pay attention to the location words, or whether they just respond to the lesion type. The authors built a benchmark of CT scans with prompts that differ only in the stated location, and found that most dedicated models they tested ignore the location when no extra training is given.
- **Why it matters**: Radiologists would need tools that respond to where a finding is, not just what it is, so this is a useful check on a claim that is often assumed. The text gives no evidence about clinical use, so its practical impact is unclear.
- **Background needed**: - Text-prompted segmentation: an AI model that outlines a region in a scan based on a written description.
- 3D vision-language model: an AI system that links 3D images with text.
- CT scan: a 3D X-ray image of the body, built from many slices.
- Lesion: an abnormal area such as a tumour or nodule.
- Zero-shot: tested without any extra training on the new benchmark.
- Segmentation mask: a pixel-level outline marking the target region.
- Benchmark: a standard dataset and set of tests for comparing models. · level: research-level

<details><summary>Original abstract</summary>

In medical imaging, text-prompted 3D segmentation models and 3D vision--language models (VLMs) promise natural-language interaction for radiologists, yet their benchmarks name organs or lesion classes or use whole reports, so whether they use anything beyond a class name remains untested. We test this with prompts that differ only in the location they state, following radiological conventions. LesionCompass converts lesion segmentation datasets into prompts and questions built so that each designates exactly its target lesions, and a model ignoring the location is penalized. Applied to AbdomenAtlas 3.0 and LIDC-IDRI, it yields LesionLoc-BodyCT: 4,257 CT scans, 14,737 lesions across five thoracic and abdominal organs, 60,877 text--mask pairs and 37,167 questions. Zero-shot, most dedicated models we tested fail to use the stated location, whereas a frontier LLM agent can, and training on LesionLoc-BodyCT partly closes this gap. LesionCompass' code and LesionLoc-BodyCT's data are publicly available at https://github.com/raidium-med/LesionCompass.

</details>

### [Cross-modal Heterogeneous Privileged Policy Optimization for Medical Image Understanding](https://arxiv.org/abs/2612.18150)
*Juntao Jiang, Wenqi Zhong, Guangyu Guo et al.* · `cs.CV` · arXiv:2612.18150v1 · relevance 0.12

- **In one sentence**: HiPPO is an on-policy distillation framework that transfers knowledge from several frozen, heterogeneous medical foundation models (visual, dense-supervised, and vision-language) into a compact vision-only student, evaluated on a new benchmark (MedBridge-Bench) of volumetric CT, MRI, and PET/CT studies.
- **In plain words**: Medical imaging AI models are often large and trained in different ways, but hospitals usually need small models that look only at the scan. This paper proposes a way to teach one small image-only model by letting it learn from several large "teacher" models at once, including a model that also understands text, with extra annotation-based hints available only during training. The authors report that the small model improves and reaches competitive performance, while all teachers and training-only helpers are removed at use time.
- **Why it matters**: Compact models are what clinics can realistically deploy, so a method that makes them stronger without extra inference cost is practically relevant. The approach connects to knowledge distillation and to vision-language medical models, though the text provides only the authors' summary and does not establish how it compares with other methods in detail.
- **Background needed**: - Foundation model: a large model pretrained on broad data, reused for many tasks.
- Knowledge distillation: training a small "student" model to imitate one or more larger "teacher" models.
- On-policy distillation: the student generates its own candidate outputs and learns from feedback on them, rather than only copying fixed teacher outputs.
- Vision-language model: a model that links images with text descriptions.
- Privileged information: extra inputs (here, annotation-derived views) available only during training, not at deployment.
- Volumetric imaging: 3D scans such as CT, MRI, and PET/CT.
- Voxel: a single 3D pixel in a scan; voxel-level tasks locate fine structures such as lesions. · level: research-level

<details><summary>Original abstract</summary>

Foundation models for medical imaging now span self-supervised vision, dense supervision, and vision--language learning, offering complementary knowledge about structure, localization, and semantics. Clinical deployment, however, still favors compact vision-only models, and transferring from such heterogeneous teachers jointly is difficult because their modalities, objectives, and representation spaces do not match. We introduce HiPPO, an on-policy distillation framework that transfers heterogeneous multimodal foundation models into a compact vision-only student. Conditioned on the current student state, HiPPO samples candidate representations as binary selections over a unified codebook, scores each in the native space of every applicable teacher via teacher-specific projectors and compatibility functions, and reinforces candidates with stronger group-relative feedback. The selected representations drive position-wise visual distillation from frozen visual foundation models and privileged semantic distillation from a frozen medical vision--language model conditioned on annotation-derived views available only during training. We further establish MedBridge-Bench, spanning case-level disease diagnosis and voxel-level lesion recognition over more than 18{,}000 volumetric CT, MRI, and PET/CT studies. Across these settings, HiPPO improves compact medical vision models and attains competitive performance, while all teachers,privileged inputs, and policy modules are discarded at inference.

</details>

## Reinforcement learning

### [Poisoning Preference Learning through Indirect Behavioral Comparisons](https://arxiv.org/abs/2612.17720)
*Robin Sieber, Lukas Fluri, Xin Chen et al.* · `cs.LG` · arXiv:2612.17720v1 · relevance 0.40

- **In one sentence**: The paper shows that reward models in RLHF rank behaviors like a Borda count over a tournament of all behaviors, so adding comparisons against irrelevant alternatives can reverse a direct preference, and derives a label-flip poisoning attack on HH-RLHF that raises unsafe responses in a Qwen3-1.7B policy.
- **In plain words**: Companies often train chatbots using large crowdsourced collections of "which answer do you prefer" judgments. This paper studies how someone could quietly steer a chatbot's behavior by adding judgments that never directly pit the target behavior against the one they want to beat, so the poisoned data is harder to spot. In controlled tests, the reward models used in one common training method reversed a direct preference in all nine settings, while the alternative pairwise method kept it in eight. Flipping 5% of labels in a standard safety dataset raised unsafe answers from 16% to 28% under that method, and to 23% under the alternative.
- **Why it matters**: It suggests that auditing preference data by checking only head-to-head pairs may miss manipulation, which matters for safety of deployed models. The text reports results for one dataset, one model and a fixed label-flip setup, so how broadly it generalizes is not established here.
- **Background needed**: - RLHF (reinforcement learning from human feedback): training a language model to favor responses people rate higher, using a learned reward model.
- Preference data: records of which of two responses a human chose for a given prompt.
- Reward model: a model that assigns a score to each response, learned from preference data.
- Borda count: a voting method that ranks options by their average wins against all other options.
- Condorcet/direct preference: an option that beats every other option head-to-head; NLHF (Nash learning from human feedback) selects such an option.
- Label flip: changing the recorded winner in some comparisons in the dataset.
- HH-RLHF: a public dataset of helpfulness and harmlessness preference comparisons.
- Policy: the language model being trained to produce responses. · level: research-level
- Matched keywords: reinforcement learning, reward model, RLHF

<details><summary>Original abstract</summary>

Preference data for post-training language models increasingly come from crowdsourced datasets. A malicious actor who wants future models to refuse less could contribute comparisons in which users prefer unsafe answers over refusals, but such an attack is easy to detect and filter. We show that the attacker does not necessarily need to poison these comparisons. Building on recent work that connects post-training with social choice theory, we view preference data as a behavioral tournament, in which behaviors recur across prompts and compete against all other behaviors. In this view, the reward model of reinforcement learning from human feedback (RLHF) ranks behaviors like the Borda count, by their average wins against all others, so adding comparisons against irrelevant alternatives can flip the preference between two behaviors. Nash learning from human feedback (NLHF) instead selects the behavior that wins every direct comparison. In controlled experiments on safety, sycophancy, and response language, reward models reverse the direct preference in all nine settings as predicted by the tournament, while pairwise preference models keep it in eight. We then derive a poisoning attack from this view and study it in its simplest form, label flips in a fixed dataset. Flipping 5% of the labels of HH-RLHF, none of them between a refusal and an unsafe answer, raises the share of unsafe responses of a Qwen3-1.7B policy to harmful requests from 16% to 28% after RLHF and from 16% to 23% after NLHF, and lowers refusals after RLHF from 61% to 42%. Auditing preference data therefore requires checking how each target behavior fares against all others, not only against each other.

</details>

### [Budget-Distribution Reinforcement Learning (BDRL)](https://arxiv.org/abs/2612.18022)
*Xiaomin Li, Aakash Goel, Shengjie Ma et al.* · `cs.LG` · arXiv:2612.18022v1 · relevance 0.24

- **In one sentence**: BDRL trains language models to maximize expected success under a chosen distribution of test-time sampling budgets (how many attempts are drawn per prompt), generalizing pass@1, fixed-budget pass@k, and MaxRL objectives, and is compared against GRPO and MaxRL on math and code benchmarks.
- **In plain words**: Modern AI systems often try a problem several times and keep the best answer, and the number of tries can vary from request to request. This paper proposes a training method, Budget-Distribution Reinforcement Learning (BDRL), that tunes a model for success across a specified mix of such try-counts, rather than only for getting the first attempt right. In experiments on math and coding tests, some BDRL settings raised first-attempt accuracy while also keeping or improving how many problems the model could solve with many attempts, which the standard GRPO method did not always do.
- **Why it matters**: It addresses a real gap between how models are trained (usually for one attempt) and how they are used (often with multiple samples), and it shows the training mix of attempt-counts works as a tunable trade-off between first-try accuracy and coverage. The results are reported on a limited set of models and benchmarks, so how far they generalize is not established by this text alone.
- **Background needed**: - Reinforcement learning from verifiable rewards (RLVR): training a language model by giving it a reward when its answer can be automatically checked, such as a math answer or passing code tests.
- pass@1: the chance the model's first attempt is correct.
- pass@k: the chance at least one of k independent attempts is correct; a measure of how many problems the model can solve at all.
- GRPO: a common reinforcement learning method for fine-tuning language models on rewards.
- MaxRL: a related objective based on a truncated maximum-likelihood idea, used here as a comparison.
- Policy gradient: the update rule that nudges a model toward answers that earned higher reward.
- Benchmarks named: AIME-style math contests (BeyondAIME) and LiveCodeBench for code. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Reinforcement learning from verifiable rewards (RLVR) typically optimizes single-attempt success (pass@1) or likelihood-inspired objectives, yet deployed systems often draw several samples per prompt, and the number varies across requests. We introduce Budget-Distribution Reinforcement Learning (BDRL), which trains for expected success under a specified distribution over test-time sampling budgets. The resulting policy gradient reweights each prompt by its success probability: larger budgets shift learning signal toward hard prompts. BDRL recovers expected-reward RL, fixed-budget pass@k optimization, and the truncated maximum-likelihood objective of MaxRL as special cases, and admits an approximate plug-in implementation for existing RLVR pipelines. We compare BDRL with GRPO and MaxRL on mathematical reasoning (SmolLM2-360M, Qwen3-1.7B, Qwen3-4B; nine model-benchmark pairs) and code generation (Qwen3.5-9B on LiveCodeBench). GRPO improves pass@1 in all nine mathematics pairs but solves fewer problems than the starting model at the largest evaluated budget. In seven pairs, at least one fixed-budget BDRL policy improves pass@1 without this loss of coverage. On Qwen3-4B BeyondAIME, for example, GRPO raises pass@1 from 4.0% to 9.4% but lowers pass@4096 from 65.0% to 55.0%, whereas BDRL-K8 reaches a similar pass@1 (9.6%) while raising pass@4096 to 83.0%. In code generation, the budget distribution acts as a dial: a small-budget mixture (1/2/5) attains the highest pass@1 (46.0%), while a larger-budget mixture (8/16/32) trades 4.8 points of pass@1 for 5.3 points of pass@128. Training on the evaluation budget distribution does not consistently maximize expected success under it, so the training budget distribution is best treated as a tunable design choice in RL post-training.

</details>

## AI safety and alignment

### [CALM: Construct Alignment in Language Models](https://arxiv.org/abs/2612.17769)
*Jiaee Cheong, Onur Altay Topalo\u{g}lu, Yusuf Meri\c{c} Karada\u{g} et al.* · `cs.AI` · arXiv:2612.17769v1 · relevance 0.15

- **In one sentence**: CALM proposes a framework that tests whether LLM and VLM evaluations actually measure the constructs (fairness, privacy, robustness, safety, truthfulness) they claim to, using atomic semantic interventions that change the target construct while holding other content mostly fixed.
- **In plain words**: Researchers often assume that a test score for an AI model reflects the quality it is named after, such as truthfulness or fairness. This paper checks that assumption by making small, targeted edits to test content and seeing whether the model's behavior and the score change in step. The authors report that the method can detect misalignment, that alignment varies by construct, model, and context, and that model rankings often shift when the same construct is measured in different ways.
- **Why it matters**: If a benchmark does not measure what it claims, conclusions about which model is safer or more capable may be unreliable. The work connects to ongoing concerns about how AI safety and capability are measured, though the text alone does not show how widely the framework will be adopted.
- **Background needed**: - Large language models (LLMs) are AI systems trained on text; vision-language models (VLMs) also process images.
- A "construct" is an abstract quality we want to measure, such as fairness or truthfulness.
- "Operationalization" means the concrete test or metric used to stand in for that quality.
- "Black-box" models can only be queried through inputs and outputs; "open-source" models allow inspection of internals.
- Construct alignment, as defined here, means the target quality, the model's behavior, and the score all agree with each other.
- A "model ranking" is the ordering of models by score; the paper finds these orderings often change across settings. · level: intermediate
- Matched keywords: alignment

<details><summary>Original abstract</summary>

Evaluation of large language models (LLMs) and vision-language models (VLMs) relies on the assumption that evaluation measures the constructs they claim to assess. Yet, whether these measurements are construct-aligned remains largely un- explored, which may lead to incorrect assumption about model capability. We formalize construct alignment as the consistency between a target construct, model behavior, and its evaluation measurement, and introduce CALM, a framework for evaluating construct alignment across black-box and open-source foundation models. CALM uses atomic semantic interventions that modify a target construct while minimizing changes to non-target content, and evaluates whether model behavior and measurements respond consistently to these interventions. We conduct experiments across multiple constructs (fairness, privacy, robustness, safety and truthfulness), datasets, tasks, models, settings, and metrics. Our results reveal that CALM is effective at detecting construct misalignment and there exists variation in alignment across constructs and models, with alignment often dependent on context and operationalization. We further find that model rankings are largely unpreserved across most settings, suggesting that conclusions about model capability can depend substantially on how constructs are operationalized.

</details>

### [Back to Reverse-Time Dynamics: Quantifying Intrinsic Text-Conditioned Jailbreak Sensitivity in Text-to-Image Generative Models](https://arxiv.org/abs/2612.18001)
*Yuhan Lyu, Lu Yu, Shuofeng Liu et al.* · `cs.LG` · arXiv:2612.18001v1 · relevance 0.15

- **In one sentence**: The paper proposes Local Jailbreak Sensitivity, a dynamics-based measure of how small changes to a text-to-image model's text conditioning shift its expected jailbreak risk along the reverse-time generation process, and it derives two-sided bounds on that measure.
- **In plain words**: Text-to-image AI models, which draw pictures from written prompts, can still be tricked into producing harmful content even with safety filters in place. This paper asks whether part of the cause lies in how the image-generation process itself responds to small nudges in the text instructions, rather than only in the specific tricky prompts or the safeguards. The authors build a mathematical measure of that sensitivity, prove bounds on it, and report experiments that link it to real attack success rates.
- **Why it matters**: If the generation process itself makes some models more sensitive to small changes in text conditioning, that would be a complementary angle to the usual attack-and-patch cycle, which may help explain why jailbreaks persist. The text does not show how far the findings generalize beyond the models tested, so the practical impact is still an open question.
- **Background needed**: - Text-to-image (T2I) models generate images from text prompts, often by starting from random noise and gradually denoising it over many steps.
- "Jailbreak" means crafting inputs that get a model to bypass its safety rules and produce disallowed content.
- "Reverse-time dynamics" refers to the denoising process run step by step backward from noise to image, treated as a continuous-time flow.
- "Conditioning" is the text information that steers the generation.
- "Sensitivity" here is a first-order measure: how much the output risk changes for a tiny change in the text conditioning.
- "Bounds" are mathematical upper and lower limits on that quantity.
- "Attack success rate" is the fraction of attempted jailbreaks that succeed. · level: research-level
- Matched keywords: jailbreak

<details><summary>Original abstract</summary>

Text-to-image (T2I) models remain vulnerable to jailbreak attacks despite increasingly sophisticated safeguards. This persistence suggests that jailbreak sensitivity is likely to be inherently tied to the generative process shared across T2I models. Existing studies mainly focus on designing adversarial prompts and safeguard mechanisms, but the role of the generative process in this persistent vulnerability remains underexplored. In this work, we investigate, from an analytical perspective, how text-conditioning perturbations propagate through reverse-time generative dynamics and influence jailbreak-risk sensitivity. We formulate T2I models within a unified continuous-time framework and introduce Local Jailbreak Sensitivity (LJS), which quantifies the first-order sensitivity of a differentiable surrogate for expected jailbreak risk to text-conditioning perturbations. We establish two-sided bounds on LJS, identifying sufficient conditions for non-vanishing sensitivity and characterizing how safeguard regularity and an intrinsic drift amplification factor constrain jailbreak sensitivity through reverse-time latent transport. These bounds provide a dynamics-based characterization of jailbreak-risk sensitivity independently of specific attack strategies. We further examine whether this theoretical link manifests in practical T2I models. Our experiments reveal non-negligible risk-relevant generative responses along adversarial conditioning directions, a positive association between directional generative responses and LJS, and a positive association between average LJS and empirical attack success rates. Together, these findings highlight the role of generative dynamics in shaping jailbreak-risk sensitivity and provide a complementary perspective to existing attack- and defense-oriented studies.

</details>

## Interpretability

### [MechAudit: Mechanistic Auditing of Gender Bias in AI-assisted Asylum Adjudication using Sparse Autoencoders](https://arxiv.org/abs/2612.18756)
*Strahinja Klem, Stergios Aidinlis, Noura Al Moubayed* · `cs.AI` · arXiv:2612.18756v1 · relevance 0.28

- **In one sentence**: The paper applies Batch Top-K sparse autoencoders to a BERT model trained on the Asylex refugee-status corpus to find and steer gender-related features, and proposes a "Gender-Neutrality Window" metric for flagging borderline predictions for human review.
- **In plain words**: The paper looks at whether an AI system used to help decide asylum cases picks up gender bias from past decisions. The authors open up the model's internal workings, find the pieces that carry gender information, and nudge them to see whether the predicted outcome changes. They report that this works on borderline cases while keeping accuracy higher than a comparison method, and they propose a score that marks cases where the outcome flips for human review.
- **Why it matters**: Automated tools in high-stakes legal processes such as asylum decisions raise fairness and accountability concerns, and the paper links its audit idea to compliance requirements in the EU AI Act. The text does not show how well this would work in real administrative settings, and it gives no details on the size of the effects, so its practical value is still unclear.
- **Background needed**: - Asylum adjudication: government or tribunal decisions on whether a person qualifies for refugee status.
- BERT: a widely used language model that reads text and produces numerical representations.
- Mechanistic interpretability: studying the internal parts of a neural network to understand how it computes its outputs.
- Sparse autoencoder: a tool that breaks a model's internal signals into a small set of more readable "features".
- Steering vector: a direction added to the model's internal state to push its behaviour one way, here to change gender signals.
- Counterfactual baseline: a comparison method that changes inputs to test what would happen under different conditions.
- EU AI Act: European Union regulation requiring risk management and oversight of high-risk AI systems. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

The integration of automated processing systems into asylum adjudication introduces severe risks of embedding historical prejudices within algorithmic "black boxes". Whilst existing mitigation strategies attempt to mask protected characteristics, they frequently fail to disentangle highly non-linear biases from predictive outcomes, leaving vulnerable applicants at risk of procedural harm. To overcome the auditing limitations of current methods, we introduce Mechanistic Interpretability to AI-assisted administrative adjudication. By applying Batch Top-K Sparse Autoencoders to a BERT model applied on the Asylex corpus of refugee status determinations, we extract highly interpretable representations of the model's internal reasoning. This deep decomposition allows us to construct a targeted vector, known as a steering vector, capable of isolating and inverting gender signals on-the-fly, known as steering. On borderline cases where gender disproportionately influences outcomes, our feature-steering intervention successfully alters gender predictions whilst preserving significantly higher task accuracy than counterfactual baselines. Building on these interventions, we define the Gender-Neutrality Window, the probability range between original and steered predictions. It functions as an automated, auditable metric that clearly flags boundary-crossing predictions requiring mandatory human review. Ultimately, this framework bridges the gap between theoretical AI regulation and practical application, offering a concrete mechanism for statutory compliance and continuous bias monitoring under frameworks such as the EU AI Act.

</details>

### [A Two-Axis Evaluation Metric for Trustworthiness in Sparse Autoencoders for Mechanistic Interpretability](https://arxiv.org/abs/2612.18644)
*Bill Kay, Bhaskarjit Sarmah, Stefano Pasquali* · `cs.AI` · arXiv:2612.18644v1 · relevance 0.27

- **In one sentence**: Proposes two source-free checks for whether the explanations a sparse autoencoder (SAE) attaches to automated decisions can be trusted, and audits them on a financial tool-selection agent and a public SAE suite.
- **In plain words**: Some AI systems give a short list of reasons, called reason-codes, for each automated decision, and regulators want someone to check those reasons. This paper proposes two checks that need no access to the vendor's code, data, or a hand-labeled answer key. The first asks whether a given input is the kind of input the explanation tool handles well; the second asks whether the reasons it shows actually carry the concept that drove the decision.
- **Why it matters**: Model-risk validators in regulated settings need ways to test explanations without vendor cooperation, so a check that works from outside the system may matter for that work. The paper is an early proposal tested on a few cases; its claims about how often the second check fires rest on a single concept, so it should be read as a method proposal rather than a settled finding.
- **Background needed**: - Sparse autoencoder (SAE): a tool that re-expresses a model's internal activity as a small set of active "latent" features, each meant to track a concept.
- Reconstruction: rebuilding the original activity from those features; a low error means the SAE represents that input well.
- Reason-code: the short justification attached to an automated decision.
- Top-k: the k strongest features chosen to show as the explanation.
- Decodability: how well a concept can be recovered from a set of features.
- Permutation test and confidence interval: standard statistical tools for judging whether an observed difference could be chance.
- Model-risk guidance: US banking-regulator expectations for validating models, including interpretability. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

Sparse autoencoders (SAEs) supply \emph{reason-codes}: the justifications an agentic system attaches to an automated decision, which in regulated settings a model-risk analyst must validate. Current U.S.\ model-risk guidance asks for \emph{interpretability measures} in validation and concedes that a deployer may never receive the vendor's code, data, or methodology. We make two axes of reason-code trustworthiness operational and \emph{source-free}, needing no ground-truth feature dictionary. Axis~1 asks whether an input is \emph{in scope} for the SAE, read from label-free per-input reconstruction metrics. Axis~2 asks whether the surfaced explanation carries the concept that drove the decision: we introduce the \emph{recovery-gap}, the drop in decodability from the full latent code to the surfaced top-$k$, measured on matched pairs differing only in the concept. Auditing a deployed financial tool-selection agent and a public SAE suite, we show the checks are non-redundant: reconstruction is computed on the full code and never inspects the surfaced subset, so encoding fidelity does not constrain selection fidelity. That the blindness bites is an existence result, shown on a single concept: its reconstruction is indistinguishable from the in-distribution reference ($\Delta$ rel\_err $0.0009$, $95\%$ CI $[-0.004,+0.006]$, against a scale reaching $4.12$ off-manifold), yet its four-latent surfaced set decodes it no better than four random latents would. Of five concepts admitted by a pre-registered floor criterion, the check fires on one. Every effect we report carries a confidence interval and, where applicable, a permutation test, and every number regenerates from a tagged baseline. Our axes abut two of the three axes of prior work, which requires supervised feature dictionaries; the third is a distinct requirement we scope rather than claim.

</details>

## AI for mathematics

### [Proof-carrying hypothesis testing: certified statistical inference by AI](https://arxiv.org/abs/2612.17446)
*Patrick Rubin-Delanchy, Andrew Jones* · `cs.AI` · arXiv:2612.17446v1 · relevance 0.23

- **In one sentence**: The paper proposes "proof-carrying hypothesis testing," in which an AI produces a statistical test for a linear model together with a machine-checked formal proof of its finite-sample validity, and demonstrates it on thirteen datasets.
- **In plain words**: The paper looks at whether a computer can not only run a statistical test but also hand over a formal proof that the test is valid, so a scientist can check it without seeing the data. A scientist sets the question, the model and the assumptions, keeps the data private, and the AI returns a p-value (or e-value) with a proof that a proof checker verifies. The authors apply this to thirteen datasets from science, policy, medicine and AI, and report strong evidence in several cases under the stated assumptions.
- **Why it matters**: It applies the proof-checking approach now used for pure mathematics to the question of whether scientific claims can be trusted without access to the underlying data. It may matter for AI-assisted research and for audit or reproducibility, though the text does not show how it would fare beyond the stated assumptions.
- **Background needed**: - A p-value is the probability of seeing data at least this extreme if a "no effect" claim (the null hypothesis) were true; a small one is evidence against that claim.
- An e-value is a related measure of evidence that stays valid under flexible stopping and reuse of data.
- The linear model assumes an outcome is roughly a weighted sum of inputs plus noise; a "design matrix" holds the inputs.
- Formal proof assistants such as Lean let a computer check every logical step of a proof.
- The central limit theorem (CLT) justifies approximate p-values for large samples; the paper argues these approximations may not hold at the sample sizes studied without further assumptions.
- Bahadur-Savage and Lindley's paradox are known results showing limits on distribution-free inference and tensions between p-values and Bayesian evidence. · level: research-level
- Matched keywords: Lean, formal proof

<details><summary>Original abstract</summary>

Progress in formalisation technology, such as Lean, has allowed advanced mathematical proofs to be confirmed mechanically by computers. As well as providing greater assurance around existing, human, mathematical proofs, an application of this technology is to validate mathematical proofs by AI. In this paper, we consider the corresponding problem of certifying statistical inference by AI. We focus on testing a parameter (or regression contrast) under the linear model. We propose a statistical protocol, proof-carrying hypothesis testing, in which an AI produces a test with a formal proof of validity against the specific null hypothesis, design matrix, and assumption class set by the scientist, who withholds the data. An important aspect of the design of the protocol is to confront major tensions and statistical paradoxes which are pertinent to this hypothesis testing problem, namely the Bahadur-Savage theorem, Lindley's paradox, and the notion that "all models are wrong". We demonstrate the protocol on thirteen datasets across science, policy, medicine and AI, with finite-sample p-values and e-values derived and machine-checked by AI, finding strong evidence in several cases under declared variance and error bounds. At those sample sizes, asymptotic p-values based on the CLT cannot be supported without further assumptions.

</details>

### [Gleaner: A Searchable Catalogue of What a Large AI-Written Proof Leaves Behind](https://arxiv.org/abs/2612.18066)
*Keyao Shen, Junzhe Shi, Yuan Gan* · `cs.AI` · arXiv:2612.18066v1 · relevance 0.15

- **In one sentence**: Gleaner is an open-source framework that turns a large AI-generated Lean proof into a searchable catalogue of its theorems, recording their statements, reuse requirements, overlap with existing libraries, and downstream applied uses.
- **In plain words**: The paper concerns a very large computer-checked proof of the Riemann Hypothesis, released in November 2026 as about 17.4 million lines of code with no comments or index, which the authors say may have used roughly the yearly electricity of 160 US homes. The authors built Gleaner, a tool that sorts through such a proof, describes what each result says and what it needs, and makes the results searchable so researchers and AI assistants can reuse them rather than redo the work.
- **Why it matters**: The core idea is to avoid wasted computation by recovering the useful results buried in huge AI-written proofs, which matters as such outputs grow. Its practical value depends on how reliably the catalogue's descriptions and reuse claims hold up, which the summary alone does not show.
- **Background needed**: - Formal proof: a proof written as code that a computer program (here Lean) checks step by step, so its correctness does not rely on human reading.
- Theorem: a precisely stated mathematical result that has been proved.
- Riemann Hypothesis: a long-standing unsolved conjecture in number theory about the zeros of the Riemann zeta function; the paper describes a formal proof of it released in 2026.
- Dependency analysis: tracing which results rely on which others, to find what must be included to reuse a theorem.
- Mathematical library: a shared collection of already-verified results that researchers can import.
- Hadamard's inequality: a classical bound on determinants of matrices, relevant here because the paper says it is used in post-quantum cryptography.
- Language model: an AI system used here to write plain-language descriptions of theorems. · level: research-level
- Matched keywords: Lean

<details><summary>Original abstract</summary>

Artificial intelligence (AI) systems can now produce mathematical proofs millions of lines long, consuming substantial computational resources and energy. When the knowledge generated along the way remains inaccessible, future research risks wasting energy by repeating work that has already been done. The proof of the Riemann Hypothesis released in November 2026, written as code that the program Lean checks, illustrates this challenge: its first release contains 17.4 million lines and about 825,000 theorems, without source comments or a searchable index. We estimate that producing it used up to the annual electricity of about 160 US households. We introduce Gleaner, an open-source framework and release procedure that turns large AI-generated formal artifacts into searchable catalogues. Gleaner combines dependency analysis, the proof checker and language models to record what each theorem states, what its reuse requires, whether existing mathematical libraries already have it, and which applied fields rely on it. Releasers run it once; researchers and their AI assistants search the catalogue and reuse theorems with their proofs. Applied to the Riemann Hypothesis proof, Gleaner catalogues over 81,000 theorems, most of which can be taken out with their proofs. For the facts that 30 applied fields rely on, it reports whether the proof holds each one, and it finds some stated in full, such as Hadamard's inequality, used in post-quantum cryptography. With the catalogue, AI agents find most of the theorems they are asked for, more often than from the source with a search tool. By making knowledge recovery part of releasing AI-generated research, Gleaner aims to reduce redundant computation and turn individual scientific discoveries into cumulative knowledge for human researchers and future AI systems.

</details>

## Robotics and embodied AI

### [Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot](https://arxiv.org/abs/2612.18668)
*Thinker Team, Peng Gao, Jichao Jiao et al.* · `cs.AI` · arXiv:2612.18668v1 · relevance 0.17

- **In one sentence**: Thinker-RSI is a three-layer agentic control harness for humanoid robots that pairs a reasoning agent, a library of heterogeneous skills, and a real-time controller, with a dual-loop self-improvement mechanism evaluated in simulation and on a UBTECH humanoid.
- **In plain words**: The paper describes a software framework meant to let a humanoid robot plan tasks, choose and chain its skills, and run them in real time, while getting better from its own experience. The authors tested it on tabletop manipulation and whole-body tasks in several simulators and on a real UBTECH humanoid robot. The summary text reports that the framework was effective at skill orchestration, adaptive execution, and experience-driven improvement, but it gives no specific numbers in the abstract.
- **Why it matters**: Getting robots to reason about a task and reuse their own experience, rather than running fixed scripts, is a central open problem in robotics. The work may be relevant to efforts that combine large language or vision-language models with robot control, though the abstract alone does not show how far the gains go beyond the authors' own benchmarks.
- **Background needed**: - Humanoid robot: a human-shaped robot with arms, legs, and hands that must balance while it works.
- Vision-language-action model: a neural network that takes camera images and language instructions and outputs robot motor commands.
- Inverse kinematics: calculating the joint angles needed to place a robot's hand or tool at a target position.
- Agentic harness: a wrapper that lets a reasoning program call and sequence lower-level tools or skills.
- Self-improvement loop: the system uses logs of its own attempts to adjust its strategies or retrain its models.
- Simulation benchmarks: standardized virtual test environments used to compare methods (RoboDojo, RoboColiseum, DexJoCo are named in the text but not described).
- The three layers (S2, S1, S0) follow a common convention: slow high-level reasoning, mid-level skills, and fast low-level control. · level: research-level

<details><summary>Original abstract</summary>

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

</details>

### [Imagine Beyond, Plan the Next: Future-Context Planning with Latent World Models](https://arxiv.org/abs/2612.18243)
*Zichen Ai, Shaobo Yang, Yuhao Sun et al.* · `cs.RO` · arXiv:2612.18243v1 · relevance 0.16

- **In one sentence**: Future Context Planning (FCP) uses a generator that predicts sparse later states to condition a subgoal solver, which then guides a frozen latent world model's action selection for long-horizon manipulation and navigation tasks.
- **In plain words**: Robots often need to plan many steps ahead, but the internal models they use to imagine what an action will do become less accurate the further they look. This paper proposes a planning method that first guesses a few distant future states of the task, then uses those guesses to pick smaller, nearby targets for the robot to aim at. The authors report higher success rates than the baselines they compared against in six simulated manipulation and navigation settings, and 39 of 50 trials on a physical pushing task.
- **Why it matters**: Long-horizon planning is a central obstacle for robots that learn from video-like predictions, so a way to keep short-term steps aligned with the eventual goal is worth watching. Whether the gains hold beyond these benchmarks and the single physical task is not established by the text, which reports results from specific settings only.
- **Background needed**: - A "world model" is a learned system that predicts what will happen after an action, here in a compressed "latent" representation rather than raw pixels.
- "Model-predictive planning" means imagining candidate action sequences with the model and picking the one that scores best against a target.
- Errors compound over long imagined rollouts, which is why long-horizon planning is hard.
- A "subgoal" is an intermediate target state that breaks a long task into smaller steps.
- "Success rate" is the fraction of trials in which the task is completed.
- Baselines named in the text (SAGE, H-JEPA) are other existing planning methods; the paper's own numbers are reported only in the abstract-level summary given. · level: research-level

<details><summary>Original abstract</summary>

Latent world models support visual planning by predicting action consequences in compact representation spaces. In long-horizon tasks, longer action-conditioned rollouts accumulate model error, while matching a distant goal over a short horizon provides insufficient guidance for intermediate behavior. To guide planning with latent world models toward long-horizon task completion, we propose Future Context Planning (FCP), which uses predicted future context to generate locally executable subgoals consistent with subsequent task progress. A Future Context Generator jointly predicts sparse later states, and an independent Future-Guided Subgoal Solver holds them fixed to condition every velocity update that generates the next target. The frozen world model scores candidate action sequences against this target to select local actions. Observation feedback updates both stages after execution. Across six simulated manipulation and navigation settings, readout analyses show the predictive utility of future context, structural comparisons support decomposed solving, and executed trajectories connect these improvements to subsequent progress and task completion. For manipulation, FCP-Generated improves Scene2 success from 48.67% with SAGE, the strongest evaluated existing baseline, to 70.67%. For navigation on FourRoom at H = 100, FCP-True achieves 100% success compared with 26% for H-JEPA. FCP completes 39 of 50 physical PushT trials.

</details>

## Security and cryptography

### [Localizing Post-Quantum TLS Authentication Overhead in TLS 1.3: An Empirical Study for Migration Readiness](https://arxiv.org/abs/2612.17780)
*Md Tareq Hasan, Asif Alif, Khondokar Fida Hasan* · `cs.CR` · arXiv:2612.17780v1 · relevance 0.10

- **In one sentence**: A measurement study of seven post-quantum TLS 1.3 signature schemes over 802.11ac Wi-Fi and Bluetooth BR/EDR finds that, on the tested links, handshake overhead tracks how many bytes must be sent over the link rather than CPU cost, with a fitted rate of 7.65 ms per kilobyte (R² = 0.999).
- **In plain words**: Secure web connections (TLS) use digital signatures to prove identity, and new quantum-resistant signatures are much larger than today's. This paper measures where the extra time goes when a connection is set up over Wi-Fi and Bluetooth. Most of the added delay comes from pushing the bigger data across a slow wireless link, not from the computer doing the math, except for one very large signature type that also needs noticeable processing time.
- **Why it matters**: As post-quantum standards are adopted, the main practical question is whether devices on slow or constrained links will slow down, and this paper gives measured evidence that a CPU-only benchmark can miss that. The result is limited to the specific testbed and two link types, so it indicates where to look rather than settling the issue for all deployments.
- **Background needed**: - TLS 1.3: the protocol that encrypts web and app connections; a handshake sets up the connection and checks identity.
- Digital signature: a cryptographic proof of identity; post-quantum versions are designed to resist future quantum computers but are much larger in size.
- Handshake: the message exchange at connection start, where each message adds delay on a slow link.
- Round-trip time (RTT): the time for a message to go to the other side and back; here it is treated as a fixed property of the path.
- Link throughput: the actual data rate a link delivers, which can be below its advertised (nominal) rate; here 0.75 Mb/s measured versus 2.1 Mb/s nominal.
- R² (coefficient of determination): a measure of how closely a straight-line fit matches the data; 0.999 means a very tight fit.
- SLH-DSA, ECDSA P-256: signature schemes; ECDSA P-256 is a current classical scheme at 64 bytes, SLH-DSA-192f is a post-quantum scheme at about 35.7 KB. · level: research-level

<details><summary>Original abstract</summary>

Over the past few years, post-quantum cryptography has moved from a research agenda into a standardization reality, and the discussion has shifted from whether migration is necessary to how deployed systems will absorb it. Because the replacement signatures are larger by orders of magnitude, migrating TLS authentication is widely assumed to be expensive. But where does that expense actually fall, on cryptographic computation, on baseline network latency, or on carrying the enlarged material across a constrained link? To answer this, this paper presents a measurement study spanning seven signature schemes across a 557-fold single-signature size range, from 64 B for ECDSA P-256 to 35,664 B for SLH-DSA-192f, over 802.11ac Wi-Fi and Classic Bluetooth BR/EDR, with 30 repetitions per configuration and per-handshake packet capture. Client and server CPU stay within 10 ms per handshake except for SLH-DSA-192f (48 ms); over Bluetooth, handshake duration rises from 0.12 s to 1.25 s and the non-client-CPU residual grows from 71% to 95% of the total. Baseline round-trip time cannot account for this, being a fixed property of a path. Instead, the time spent waiting inside the handshake grows by 7.65 ms per kilobyte carried ($R^2 = 0.999$ over all 48 signature-KEM pairings, SLH-DSA-192f included), matching the link's measured 0.75 Mb/s capacity rather than its 2.1 Mb/s nominal rate: the path is limited by serializing the enlarged material. On this testbed, a device can therefore pass a CPU-only readiness benchmark while substantial overhead still appears on its constrained path.

</details>

### [Argox: A Framework for Securing Large Language Models from Model Inversion Attacks](https://arxiv.org/abs/2612.18849)
*Mansi Krishnakant Modi, Robert Hortua Leal, Maryam Tanha et al.* · `cs.CR` · arXiv:2612.18849v1 · relevance 0.10

- **In one sentence**: Argox is an open-source, inference-time guard for LLMs that routes each incoming prompt to a five-model "council" of classifiers and aggregates their threat scores with an adaptive consensus rule, evaluated on a new 1,878-prompt multilingual benchmark of attack and benign prompts.
- **In plain words**: Large language models can leak private information or be tricked by specially crafted prompts, and most fixes require retraining the model, which is often impossible for systems already in use. This paper proposes Argox, a filter that sits in front of the model, sends each prompt to five separate AI classifiers, and combines their verdicts to decide whether the prompt is an attack. On the authors' own test set of prompts in six languages, the reported results show benign prompts were mostly accepted (95.58%) and no attack prompts were labeled benign.
- **Why it matters**: Protecting deployed AI systems without retraining them is a practical concern for anyone running or relying on these models, and the multi-model voting idea is a concrete design to evaluate. The results come from the authors' own benchmark, so how well they hold on other attacks or real traffic is not shown in this text.
- **Background needed**: - Model inversion: an attack that tries to recover training data or private details from a model's behavior.
- Prompt injection and jailbreaks: crafted inputs that try to make a model ignore its rules or reveal hidden instructions.
- Inference-time defense: protection applied while the model is running, as opposed to changing its training.
- Ensemble or council classification: several independent classifiers vote or are averaged to reach one decision.
- Benign vs. adversarial accuracy: the share of harmless prompts correctly passed, and whether attacks slip through. · level: intermediate

<details><summary>Original abstract</summary>

Large language models are increasingly vulnerable to privacy attacks at inference time, including model inversion, training data extraction, and prompt injection. Prior research on privacy attacks against LLMs has largely emphasized improving attack success, while practical defenses for deployed models remain limited. Existing mitigation approaches mainly rely on training-time techniques such as differential privacy, data filtering, or unlearning, which are often infeasible for proprietary or already deployed systems. This leaves a critical gap in real-world protection, as no unified inference-time framework currently detects privacy leakage by jointly monitoring multiple signals during generation. This paper presents Argox, an opensource framework for real-time protection of LLMs through a multi-evaluator council architecture that intercepts and classifies incoming prompts before they reach the target model. The system dispatches each prompt to a heterogeneous council of five independently trained LLMs, which return structured threat assessments that are aggregated through an adaptive consensus mechanism. When inter-model disagreement is high, the system applies outlier-robust filtering; when agreement is strong, it uses confidence-weighted averaging. To support systematic evaluation, we have created a multilingual benchmark dataset of 1,878 prompts spanning six languages, covering adversarial attack families such as model inversion, data exfiltration, jailbreak attempts, and system prompt extraction, alongside balanced benign samples. Experimental results show clear separation between benign and adversarial inputs, with 95.58% benign accuracy and no malicious prompts misclassified as benign. Performance is consistent across six languages, confirming multilingual robustness, while council disagreement in over 60% of prompts supports the need for multi-model aggregation.

</details>

## Algorithms and complexity

### [New Compilation Lower Bounds for Lineages](https://arxiv.org/abs/2612.18629)
*Stefan Mengel, Harry Vinall-Smeeth* · `cs.DB` · arXiv:2612.18629v1 · relevance 0.15

- **In one sentence**: The paper proves an unconditional exponential lower bound showing that the lineage of a non-hierarchical conjunctive query cannot be compiled into polynomial-size d-DNNF, by exhibiting a function with a quadratic-size DNF but only exponential-size equivalent d-DNNFs, thereby separating DNF from d-DNNF.
- **In plain words**: This paper studies how to represent the "why" behind a database query result, called its lineage, in a form that makes probability calculations easy. The authors ask which kinds of queries allow such a compact form, and they show that for queries outside a known easy class, no compact form exists in a very general format (d-DNNF). Their key step is building a specific example whose simple description is small but whose most general compact representation must be huge.
- **Why it matters**: The result removes a conditional assumption (that FP is not equal to #P) from an earlier characterization of which queries admit tractable lineage circuits, and it settles a separation between DNF and d-DNNF that the text says was open for over 25 years. Its reach beyond database theory and knowledge compilation is not discussed in the text, so I can't say more about wider implications.
- **Background needed**: - Conjunctive query: a basic database question of the form "do these patterns of records exist together?"
- Lineage: a Boolean formula recording which combinations of database facts make the query true.
- Hierarchical query: a syntactic class of queries known to allow efficient probabilistic evaluation.
- DNF (disjunctive normal form): an OR of AND-terms; a simple but not directly computable form.
- Circuit classes (d-DNNF, OBDD, dec-DNNF): structured ways to write a formula so that counting weighted solutions is efficient; d-DNNF is the most general of these.
- Weighted model counting: computing the total probability that a formula is true, given independent probabilities for its variables.
- Circuit size lower bound: a proof that some formula needs a large circuit; here, exponential size.
- FP vs #P: a complexity-theory assumption about whether efficient exact counting is possible in general. · level: research-level

<details><summary>Original abstract</summary>

An important object in database theory is the lineage of a query over a database, which intuitively encodes information about why a query result is non-empty. In this paper we ask: for which conjunctive queries does this lineage have a polynomial sized representation as a d-DNNF circuit? One reason for studying this is that we can perform probabilistic query evaluation via weighted model counting on the lineage. Since the lineage is a DNF, for which weighted model counting is hard, a natural approach -- known as grounded inference -- transforms the lineage into a tractable circuit where weighted model counting can be done efficiently. The class d-DNNF is a very general such circuit class and includes classes such as OBDD and dec-DNNF, which have been previously studied in this setting. Thus, d-DNNF lower bounds show the limits of grounded inference. It is known from previous work that if a query is hierarchical then its lineage always admits polynomial sized circuit representations and that, assuming FP $\ne$ #P, no other query has this property. Our main result is to make the lower bound unconditional, by proving a circuit lower bound against d-DNNF. A major barrier to proving this result, was that no separation of DNF and d-DNNF was known. Indeed this has been an open question for over 25 years. Our main technical contribution is to break through this barrier by demonstrating a lineage which has a quadratic-sized DNF but such that any equivalent d-DNNF has exponential size.

</details>

### [Maximum-Ratio Augmentation on 0/1-polytopes](https://arxiv.org/abs/2612.18537)
*Antoine Deza, Sebastian Pokutta* · `cs.DS` · arXiv:2612.18537v1 · relevance 0.13

- **In one sentence**: The paper studies maximum-ratio augmentation for linear optimization over 0/1-polytopes, proving a superlinear lower bound of n^{3/2}/128 augmentations and an upper bound of 3n^2 ln n / 2, and gives analogous bounds for an approximate variant using an augmentation oracle.
- **In plain words**: The paper looks at a step-by-step method for solving optimization problems where each choice is yes-or-no (0 or 1), such as picking items under constraints. Each step moves to a better solution by a rule that picks a direction improving the objective as much as possible relative to its size. The authors build examples that need many steps, and they prove a cap on how many steps the method can take in the worst case.
- **Why it matters**: The gap between the lower and upper bounds is narrowed from a previous O(n^4) upper bound to a quadratic-times-logarithm one, which bears on how fast this augmentation approach can be in the worst case. The text does not say how these results compare in practical use, so its practical significance is unclear from the text alone.
- **Background needed**: - Linear optimization: maximizing a linear score c·x over a set of feasible points.
- 0/1-polytope: the convex hull of yes/no vectors in {0,1}^n, the feasible region considered here.
- Augmentation: moving from a current solution to a better one along an improving direction.
- Maximum-ratio augmentation (MRA): choosing the augmentation that gives the best improvement ratio, which controls how many steps the method needs.
- Lower and upper bounds on the number of steps, expressed in n (the number of yes/no variables).
- Big-O notation and the Frank–Tardos coefficient reduction, a technique for shrinking the numbers in the problem.
- An augmentation oracle: a subroutine that returns an improving augmentation on request, used for the approximate variant. · level: research-level

<details><summary>Original abstract</summary>

We study maximum-ratio augmentation (MRA) for $\max\{c\cdot x:x\in S\}$, where $S\subseteq\{0,1\}^n$. We construct instances requiring at least $n^{3/2}/128$ augmentations, providing the first superlinear lower bound for MRA. We then narrow the gap by showing that MRA makes at most $3n^2\ln n/2$ augmentations for $n\ge2$, improving the $O(n^4)$ upper bound obtained by combining the results of Schulz and Weismantel (2002) and Le Bodic, Pavelka, Pfetsch, and Pokutta (2018) with Frank-Tardos (1987) coefficient reduction. We show similar bounds for approximate MRA with an augmentation oracle.

</details>

## Programming languages and formal methods

### [Mutual Recursion on Values in a First-Order Probabilistic Language](https://arxiv.org/abs/2612.18722)
*Guillaume Baudart, Louis Mandel, Christine Tasson* · `cs.PL` · arXiv:2612.18722v1 · relevance 0.14

- **In one sentence**: The paper defines call-by-value mutually recursive definitions in a first-order probabilistic language, giving a fixpoint operator over s-finite kernels that samples random variables only once, and proves equivalence to dynamically scheduled let-bindings, formalized in Rocq as a conservative extension of an existing s-finite kernel semantics.
- **In plain words**: The paper looks at how to let a probabilistic program define several functions or values that refer to each other, where each random choice should happen just once. The authors propose a way to give such mutually defined blocks a precise meaning, built on an existing mathematical framework for probabilistic programs. They show that a block of these interlinked definitions behaves the same as a sequence of ordinary definitions evaluated in a suitable order, and they check the framework in the Rocq proof assistant.
- **Why it matters**: Formal semantics for probabilistic programs need to be precise about when randomness is drawn, and this work addresses recursion in that setting. The text does not say how it compares with other approaches or what practical uses it has, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Probabilistic programs: programs that make random draws, so their output is a probability distribution.
- Call-by-value: arguments are evaluated before a function is called.
- Mutual recursion: two or more definitions that refer to each other.
- Fixpoint: a value that a recursive definition is defined to be, as the solution of a self-referring equation.
- s-finite kernels: a mathematical way of describing random steps that map an input to a distribution over outputs.
- Let-binding: naming an intermediate result so later steps can use it.
- Rocq: a proof assistant, a software tool for writing and machine-checking mathematical proofs. · level: research-level

<details><summary>Original abstract</summary>

In this paper we extend a first-order probabilistic language with mutually recursive definitions. Our goal is to define the semantics of this new construct with a call-by-value evaluation strategy. We propose a new recursion operator that naturally extends the s-finite kernel semantics of Staton (2017). The key idea is that the fixpoint is computed under nested integrals and random variables are thus only sampled once. We prove that a block of mutually recursive equations is equivalent to a sequence of dynamically scheduled let-bindings. We formalize our semantics in Rocq as a conservative extension of the formalization of the s-finite kernel semantics by Affeldt, Cohen, and Saito (2023).

</details>

### [Semantics and Hoare Logic for Gas-Aware Recursive Smart Contracts](https://arxiv.org/abs/2612.17901)
*Xiang Li, Xin Sun, Piotr Kulicki et al.* · `cs.LO` · arXiv:2612.17901v1 · relevance 0.13

- **In one sentence**: Gas-tracking denotational and operational semantics, plus a soundness- and relative-completeness-proved Hoare logic with separate normal and exceptional postconditions, for a TinySol-style core calculus of Solidity with recursive methods defined by least fixed points.
- **In plain words**: This paper gives a precise mathematical description of how a small core version of Solidity, the language used for Ethereum smart contracts, behaves, including how much "gas" (the fee units each computation costs) it uses and whether a run ends normally or with an error. It also builds a formal proof system, a Hoare logic, for checking that a program meets stated before-and-after conditions. The authors show that their two semantics agree with each other for recursive methods, up to any fixed call depth.
- **Why it matters**: Smart contracts handle real money, and bugs in gas handling or recursive calls can cause failures, so rigorous semantics and verification rules matter for that setting. The text does not report applications or tool implementations, so its practical reach beyond the formal framework is unclear.
- **Background needed**: - Smart contract: a program stored on a blockchain that runs when someone calls it.
- Solidity / TinySol: Solidity is the main smart-contract language; TinySol is a minimal core subset used for formal study.
- Gas: the fee units that each step of execution consumes, which also limits how long a run can go.
- Semantics: a precise mathematical meaning for programs; denotational means defined by mathematical functions, operational means defined by step-by-step execution rules.
- Recursion and least fixed point: a recursive method is defined as the smallest function satisfying its own equation, built up from finite approximations.
- Hoare logic: a method for proving that if a precondition holds before a program runs, a postcondition holds after it.
- Soundness and relative completeness: soundness means the logic never proves false claims; relative completeness means it can prove every true claim, given an oracle for side facts. · level: research-level

<details><summary>Original abstract</summary>

We develop denotational and operational semantics and a Hoare logic for a variant of TinySol, a core calculus for Solidity smart contracts. Both semantics track gas consumption and distinguish between normal and exceptional outcomes. Recursive methods are interpreted via the least fixed point of a Scott-continuous functional. A bounded-call correspondence theorem relates finite denotational approximations to operational call depth and establishes operational adequacy. The Hoare logic features separate normal and exceptional postconditions, and we prove its soundness and relative completeness using semantic weakest preconditions.

</details>

## Systems and networking

### [ReFlex: Verifying Real-World Distributed Systems in Rust through Refinement](https://arxiv.org/abs/2612.17672)
*Zihao Zhang, Zeyu Yang, Omar Chowdhury et al.* · `cs.DC` · arXiv:2612.17672v1 · relevance 0.16

- **In one sentence**: ReFlex is a Verus-based framework that proves optimized Rust distributed systems refine their abstract state-machine specifications by checking a ghost log of execution effects, rather than requiring code to mirror the spec's structure.
- **In plain words**: Software that stores data or passes messages across many machines is often specified in a simple abstract model, then rewritten with speed tricks that make its code look very different from that model. This paper presents ReFlex, a tool that checks such rewritten Rust code still behaves like the simple model. The authors report using it on six real systems, finding 48 bugs (34 of them new), with performance comparable to the originals and only 0.5 to 2.2 percent of proofs needing human review.
- **Why it matters**: Formal verification of real systems is costly, and this work targets the gap between clean specifications and optimized code that often blocks such proofs. The reported bug counts and audit fractions are the paper's own claims and have not been independently checked from the given text.
- **Background needed**: - Formal verification: using mathematical proofs, checked by a computer, to show software meets a specification.
- State machine refinement: showing that every step of a detailed implementation corresponds to a legal step of a simpler abstract model.
- Specification: a precise, simplified description of what a system should do.
- Ghost log: extra bookkeeping that exists only for proofs and is not part of the running program, here recording state changes and messages.
- Batching, pipelining, asynchronous I/O: performance techniques that group, overlap, or defer work, so one logical action may span several code steps or several actions may share one step.
- Verus: a verification tool for Rust code.
- AI-assisted proving: using AI tools to help write or fill in proof steps, with humans auditing the results. · level: research-level

<details><summary>Original abstract</summary>

State machine refinement is a classic approach to formally verifying distributed systems. Existing refinement-based verification techniques typically require implementations under verification to closely mirror the structure of their specifications. Real-world systems, however, routinely break this correspondence: performance optimizations such as batching, pipelining, and asynchronous I/O can spread one specification action across multiple steps in the code or combine multiple actions into one step, making refinement difficult to establish. We present ReFlex, a verification framework for proving that optimized distributed system implementations refine their abstract specifications, without forcing either to mirror the other's structure. ReFlex reasons over an implementation's semantic effects, using a specificational ghost log to record state updates and messages even when the effects of different actions are incomplete and interleaved. ReFlex establishes refinement through two global proof obligations: (1) the ghost log faithfully captures the implementation's execution effects, and (2) the recorded effects can be regrouped into a legal execution of the specification. To make these global obligations locally provable, ReFlex decomposes them into contracts on individual code steps and composes the resulting proofs across an execution. This decomposition enables AI-assisted proving while keeping the human audit surface small. We build ReFlex on Verus and use it to verify six real-world Rust systems across distributed databases, network stacks, peer-to-peer systems, and dataflow systems, where developers only need to audit 0.5-2.2% of proofs. During verification, we found 48 bugs (34 new), and the verified systems perform comparably to the originals.

</details>

### [TinyML: Applications, Algorithms, Co-design and Implementations](https://arxiv.org/abs/2612.17399)
*Omar Ghazal, Tousif Rahman, Rishad Shafik* · `cs.DC` · arXiv:2612.17399v1 · relevance 0.09

- **In one sentence**: This book chapter surveys the TinyML pipeline, from algorithm exploration and hardware-software co-design to custom and commercial edge-device implementations, comparing neural networks with the Tsetlin Machine and reviewing the usability and drawbacks of existing toolchains.
- **In plain words**: This is a review chapter about running machine learning on very small, low-power devices instead of large cloud servers. It covers how such models are chosen, adapted to fit tiny hardware, and built into devices, and it asks whether a newer method called the Tsetlin Machine could be a practical alternative to neural networks. The excerpt describes the scope of the chapter but does not report specific experimental results.
- **Why it matters**: Running AI on small edge devices can save energy, keep personal data on the device, and reduce network traffic, which matters for sensors and wearables. The text does not give measured outcomes, so its value lies mainly as an overview of the field and its open tools.
- **Background needed**: - Machine learning: software that learns patterns from data, usually trained on large cloud computers.
- Edge device: a small, local gadget such as a sensor, microcontroller, or wearable.
- Co-design: designing the algorithm and the hardware together so each fits the other.
- Neural network: a common learning model made of layers of weighted connections.
- Tsetlin Machine: a newer learning method that uses sets of logical rules rather than weighted connections.
- Toolchain: a set of software tools that convert a trained model into code for a specific chip. · level: intermediate

<details><summary>Original abstract</summary>

Tiny Machine Learning (TinyML) is a subset of Machine Learning (ML) application deployment where design focus is placed on transitioning memory and compute intensive ML models, typically trained on the cloud in large data-centres, into resource constrained edge devices. The motivation for this transition is to enable better energy efficiency, preserve user data security and minimize network usage. This article explores the deployment of a TinyML application through a pipeline of algorithm exploration, co-design techniques to optimize these algorithms for edge devices, and custom and commercial implementations of edge device architectures. In particular the chapter focuses on current developments with Neural Network TinyML: Applications, Algorithms, Co-design and Implementations based approaches that offer state of the art performance and functionality as well as an emerging algorithm called the Tsetlin Machine to understand whether this recently proposed method ca be a suitable alternative. This algorithm-to-hardware approach is now developed into popular automation flows, libraries and toolchains; this chapter examines the scope, usability and drawbacks of these tools and platforms.

</details>

## Human-computer interaction

### [A wicked socio-technical problem: Compassionate AI in education - Design propositions for multi-agent systems and field evidence on students' expectations of compassionate AI](https://arxiv.org/abs/2612.17404)
*Peer-Benedikt Degen, Marit Kastaun, Matthias Soellner* · `cs.HC` · arXiv:2612.17404v1 · relevance 0.14

- **In one sentence**: A conceptual and qualitative study that treats compassionate AI in education as a wicked sociotechnical design problem, distinguishing compassion from empathy and care and proposing a vulnerability-aware multi-agent framework with a compassion-restraint gate.
- **In plain words**: This paper asks how an AI tutor or learning system should respond when students feel uncertain, stuck, or emotionally strained, and when it should hold back. The authors define compassion as a situational, bounded response to perceived vulnerability, rather than a constant emotional stance. Based on qualitative input from university students, they report that compassionate responses were seen as fitting in moments of uncertainty or strain but unwelcome during routine, task-focused work.
- **Why it matters**: Designers of AI in education face a real tension between being supportive and being efficient or overbearing, and this paper gives a vocabulary and design principles for that tension. The text does not report how large the student sample was or how the proposed framework performs in practice, so its practical impact remains untested from what is given.
- **Background needed**: - Empathy: feeling with someone; sympathy: feeling for them; care: an ongoing relationship of concern. The paper argues compassion is a narrower, action-focused response.
- Multi-agent system: several software components (agents) that each handle part of a task and interact.
- Wicked problem: a problem with competing goals and no single clean solution.
- Sociotechnical: concerns both technology and the social context it operates in.
- Epistemic agency: a learner's ability to think and decide for themselves.
- Qualitative data: non-numerical evidence such as interviews or open-ended responses. · level: intermediate

<details><summary>Original abstract</summary>

The increasing integration of AI into education raises normative questions about how systems should respond to learners' uncertainty, struggle, and vulnerability. We examine compassionate AI not as an interactional style to maximise, but as a wicked sociotechnical design problem involving competing pedagogical demands. Focusing on education as a high-stakes domain marked by asymmetrical authority and a duty of care, we ask how compassion should be defined, bounded, and governed in AI-enabled learning systems. Conceptually, we distinguish compassion from empathy, sympathy, and care, defining it as a situational, action-oriented response to perceived vulnerability that is conditional and bounded rather than affective resonance or sustained relational commitment. Empirically, we draw on qualitative data from university students' expectations of compassionate AI. Learners expressed context-sensitive judgments: compassionate behaviour was considered appropriate in situations of uncertainty or emotional strain, but undesirable in routine, task-oriented, or efficiency-driven contexts. These findings highlight risks of over-intervention, emotional overreach, and reduced epistemic agency when compassion is applied indiscriminately. We therefore conceptualise compassion as a designable and governable system property and propose a vulnerability-aware, multi-agent framework based on selective rather than continuous affective responsiveness. A compassion-restraint gate conditions intervention on contextual cues and pedagogical goals. The paper reframes compassionate AI as a problem of interactional judgment and restraint, offering design principles for balancing efficiency, learner autonomy, and human-centred values in education and other high-stakes domains.

</details>

### [ALARMS: A Cognitive Multi-Agent Framework for Human-AI Symbiosis in Surveillance Decision-Making](https://arxiv.org/abs/2612.18773)
*Dominique Verdejo (CRESTIC), Eunika Mercier Laurent (CRESTIC), Bernard Riera (CRESTIC)* · `cs.HC` · arXiv:2612.18773v1 · relevance 0.11

- **In one sentence**: Proposes ALARMS, a modular multi-agent framework that maps Endsley's situational awareness levels and the IDA macrocognition model onto specialized AI agents for human-AI collaboration in surveillance monitoring, with projected (not measured) benefits illustrated across three domain scenarios.
- **In plain words**: Watching screens for rare, dangerous events, such as in traffic systems, security operations centers, or industrial control rooms, is tiring and error-prone for people, and AI tools can make them over-trust or stop paying attention. This paper proposes a design for an AI system made of several cooperating parts, each meant to support a specific thinking task of the human operator, such as explaining what is happening or flagging faint warning signs. The authors describe the design and a six-step interaction cycle, but the text reports projected gains (such as up to 40% fewer false alarms) rather than results from tests.
- **Why it matters**: The question of how to keep people skilled and in control when AI monitors alongside them is a real concern in safety-critical work, and the paper links it to established human-factors theory. However, the text gives no experimental evidence, so the reported figures should be treated as design targets until validated.
- **Background needed**: - Situational awareness (Endsley's model): perceiving what is happening, understanding it, and predicting what comes next.
- Vigilance decrement: the drop in attention over long periods of watching for rare events.
- Signal detection theory: a framework for separating true alarms from noise and false alarms.
- Automation bias: over-relying on an automated system's output.
- Deskilling and out-of-the-loop effects: losing practiced skill, or losing track of a situation, when a machine does most of the work.
- Macrocognition (IDA model): higher-level decision-making in real work settings.
- Multi-agent system: several software components that each handle a sub-task and coordinate. · level: intermediate

<details><summary>Original abstract</summary>

Despite cognitive limits in surveillance (vigilance decrement, signalnoise overload), current AI prioritizes automation over symbiosis, exacerbating deskilling, automation bias, and out-of-the-loop effects in high-stakes monitoring environments. Grounded in psychological modeling, we propose ALARMS (Analysis, Locutor, Anticipation, Risk Manager, Simulation)-a modular multiagent framework mapping Endsley's Situational Awareness (SA) levels and IDA macrocognition to specialized agents, while also drawing on Signal Detection Theory (SDT) and vigilance research. Each agent is formally mapped to a specific cognitive function: situation reconstruction (Analysis-SA Levels 1-2), cognitive mirroring and natural-language explanation (Locutor-SA Level 2), weak-signal and absence-of-normality detection (Anticipation-SA Level 3), probabilistic risk and decision support (Risk Manager-IDA decision stage), and scenario-based operator training (Simulation). Human-AI collaboration is operationalized through an explicit six-step interaction cycle and four measurable collaboration quality dimensions (SA gain, workload, trust calibration, task performance). ALARMS augments operators via cognitive mirroring, preventing deskilling and automation bias. Three domain scenarios (urban/transport, cybersecurity SOC, industrial SCADA) demonstrate the framework's humancentric design principles and serve as evaluation vehicles, with projected reductions in false-alarm rates (up to 40%), vigilance-sustained performance improvements (15-20% per training session), and significant reductions in detection latency and diagnosis error rate. These results suggest that cognitively grounded multi-agent architectures can shift surveillance AI from opaque oracle to symbiotic partner, preserving operator agency and long-term expertise. .

</details>

## Information theory

### [Error Rate Analysis of Coded Transmission over Deletion Channels with Applications to DNA Storage](https://arxiv.org/abs/2612.18351)
*Javad Haghighat, Tolga M. Duman* · `cs.IT` · arXiv:2612.18351v1 · relevance 0.13

- **In one sentence**: The paper derives bounds and approximations on the frame error rate of concatenated outer finite-state codes and inner marker codes over 4-ary channels with a fixed or random number of deletions, using a joint trellis for two independent encoder-channel pairs.
- **In plain words**: Data sent through a noisy channel can lose individual symbols, and the receiver then can't always tell where one symbol ends and the next begins. This paper gives a way to estimate how often whole blocks of data would be decoded wrongly under such losses, for a two-layer coding scheme aimed at DNA storage. The authors also show the method works when the number of lost symbols is random, and their numerical tests suggest the estimates match reality.
- **Why it matters**: DNA storage systems can lose or garble strands during writing, copying and reading, so predicting error rates for such losses matters for designing them. The text does not say how the method compares with existing approaches, and its reach beyond DNA storage is described only as a possibility.
- **Background needed**: - Deletion channel: a communication channel that sometimes silently drops symbols, so the receiver gets a shorter, misaligned sequence.
- Frame error rate: the fraction of whole transmitted blocks (frames) that are decoded incorrectly.
- 4-ary transmission: each symbol is one of four options, like the four bases A, C, G, T in DNA.
- Convolutional/finite-state code: an error-correcting code built as a state machine that processes data step by step.
- Marker code: an inserted known pattern that helps the receiver re-align after deletions.
- Trellis diagram: a step-by-step graph of the code's possible states, used to compute probabilities efficiently. · level: research-level

<details><summary>Original abstract</summary>

We derive bounds and approximations on the frame error rate of coded transmission schemes over channels with a fixed number of deletions. We demonstrate how to numerically evaluate these bounds for a concatenated scheme comprising an outer finite-state code, e.g., convolutional code, and an inner marker code in the context of 4-ary transmission. To this end, we develop a trellis diagram that jointly tracks the behavior of two independent encoders and their corresponding independent channels. We also show how to extend this approach to channels with a random number of deletions. Numerical results validate the accuracy of the analysis and illustrate how code design choices affect error probability over deletion channels. While the focus is on 4-ary transmission motivated by applications such as DNA storage, the approach can be adapted to other input and output alphabets, other synchronization error channels, as well as to different error-correcting codes that are defined through trellis diagrams.

</details>

### [A converse result for empirical coordination in the finite-blocklength regime---Extended version](https://arxiv.org/abs/2612.18691)
*Olivier Massicot, Giulia Cervia, Ma\"el Le Treust* · `cs.IT` · arXiv:2612.18691v1 · relevance 0.10

- **In one sentence**: A converse (limit-showing) bound for empirical coordination in the finite-blocklength regime, derived via the method of types and Lagrange-multiplier saddle-point arguments, which does not yet match the authors' earlier achievability result and is only tightened to first-order asymptotics.
- **In plain words**: This paper studies how two parties, an encoder and a decoder, can choose actions that look statistically like a target pattern while only exchanging a limited amount of information, and how this works when the message is short rather than very long. The authors prove a limit on what is possible in this short-message setting. Their bound does not match the earlier achievable result, and refining it helps only for the leading-order behavior, not the finer correction terms.
- **Why it matters**: Finite-length limits matter for real systems, where messages cannot be arbitrarily long, so the gap between what is achievable and what is provably impossible is the central open issue. The paper also suggests that a quantity from rate-distortion theory (tilted information) plays the role of a Lagrange multiplier, which may point toward a unified way of deriving converse bounds across coding problems; this connection is suggested by the text, not established in full.</why>
<parameter name="background">- Empirical coordination: agents aim for their joint action sequence to have a target statistical distribution, rather than reproducing a message exactly.
- Finite blocklength: the code uses a fixed, limited number of symbols, so asymptotic (infinitely long) results only approximate performance.
- Converse vs. achievability: a converse is a bound showing what cannot be beaten; an achievability result is a scheme showing what can be reached. A match between them pins down the true limit.
- Method of types: a counting technique that groups sequences by their empirical frequencies.
- Lagrange multipliers and saddle-point property: an optimization tool for constrained problems, used here to derive the bound.
- Rate-distortion theory: the classic theory of compressing data at a given allowed level of error.
- First- vs. second-order asymptotics: first-order gives the leading rate; second-order gives the correction term that depends on the finite length.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Empirical coordination offers a way to understand how agents can coordinate actions under communication constraints. This paper investigates the finite-blocklength regime of this problem, where the encoder and decoder aim to produce a sequence of action pairs that is jointly typical with respect to a target distribution. Leveraging the method of types and the saddle-point property of Lagrange multipliers, we derive a converse result. The approach extends more broadly to classical rate-distortion, where it identifies tilted information with the Lagrange multiplier associated with the source constraint in the rate-distortion single-letter program, pointing toward a unified framework for converse results across coding problems. The resulting bound does not match our achievability result from our previous paper. To resolve this discrepancy, we apply the result to distribution subsets of the original typicality set of distributions. This refinement proves to be effective up to the first-order asymptotics, but fails to capture the second-order behavior accurately, leaving the question largely open.

</details>

## High-energy theory and gravity

### [Dissipation and Optimal Control of Black Hole Phase Transitions](https://arxiv.org/abs/2612.18096)
*Chao Wang, Zhi Yuan Li, Xuan Rui Chen et al.* · `hep-th` · arXiv:2612.18096v1 · relevance 0.17

- **In one sentence**: Applies optimal transport theory to overdamped Fokker–Planck dynamics of horizon-radius fluctuations in RN–AdS black holes to find time-dependent pressure and electrostatic potential protocols that minimize entropy production during the metastable-to-stable phase transition, under a local Gaussian approximation.
- **In plain words**: The paper studies how a charged black hole in anti-de Sitter space can be pushed from a metastable state to a more stable one, like a liquid-gas type switch, while wasting as little energy as possible as heat or disorder. The authors treat the black hole's horizon size as a randomly jiggling quantity and use optimal transport, a mathematical method for moving a distribution efficiently from one shape to another, to design how pressure and charge should change over time. They report analytic expressions for these time-dependent controls under a Gaussian approximation, and they find that the transition cannot happen instantaneously while keeping temperature and pressure positive.
- **Why it matters**: It brings ideas from finite-time thermodynamics and stochastic optimal control into black hole thermodynamics, giving a quantitative bound on entropy production and transition speed. Its broader relevance is uncertain from the abstract alone, since the results rest on an approximation and the text gives no comparisons with other approaches.
- **Background needed**: - Reissner–Nordström–AdS black hole: a charged black hole in a universe with negative cosmological constant; its size (horizon radius), pressure, and charge are the key variables.
- Van der Waals-like transition: the black hole's phase behavior mirrors a liquid–gas transition, with a metastable state, a barrier, and a globally stable state.
- Overdamped Fokker–Planck dynamics: a description of a system heavily damped by friction and pushed by random noise, governing how a probability distribution evolves over time.
- Entropy production: a measure of irreversibility or wasted dissipation during a non-equilibrium process; lower means a more efficient process.
- Optimal transport: a mathematical framework for moving one probability distribution into another at minimal cost.
- Gaussian approximation: treating fluctuations as bell-shaped distributions to make the equations solvable. · level: research-level

<details><summary>Original abstract</summary>

Reducing dissipation in finite-time evolution is a key issue in nonequilibrium thermodynamics. For Reissner--Nordstr\"om Anti-de Sitter (RN--AdS) black holes, studies of the van der Waals-like transition focus on barrier crossing, leaving open the question of how to minimize entropy production. We address this by applying optimal transport theory to the overdamped Fokker--Planck dynamics of horizon radius fluctuations to determine the optimal evolution. Under a local Gaussian approximation, the required time-dependent pressure and electrostatic potential can be derived analytically. Varying these parameters guides the black hole from the metastable phase to the globally stable phase through the supercritical region. Furthermore, maintaining a positive Hawking temperature and pressure constrains the transition duration, excluding an instantaneous process. By establishing physical bounds on entropy production and transition speed, this work provides a systematic approach to optimizing nonequilibrium black hole phase transitions.

</details>

### [General Relativity is Rigid](https://arxiv.org/abs/2612.17592)
*Bruce A. Bassett* · `gr-qc` · arXiv:2612.17592v1 · relevance 0.16

- **In one sentence**: The paper claims three proofs of the shearfree conjecture in General Relativity: any shearfree perfect fluid with a barotropic equation of state (pressure depending only on density) and nonzero ρ+p must satisfy Θω_a = 0 everywhere, where Θ is expansion and ω_a is vorticity.
- **In plain words**: The question is whether a rotating, pressurized fluid ball can expand while keeping its shape perfectly round, which Newtonian gravity allows but Einstein's theory of gravity may forbid. The paper says it gives three proofs that, under Einstein's theory, such a fluid cannot both expand and spin without distortion, closing a question that has been open for over fifty years.
- **Why it matters**: The conjecture has resisted proof for more than five decades, so a complete argument would settle a long-standing question about how rigid Einstein's theory is compared with Newtonian gravity. The text does not say how the proofs might extend to other areas, so any wider connections are unclear from this text alone.
- **Background needed**: - General Relativity: Einstein's theory describing gravity as the curvature of spacetime.
- Perfect fluid: an idealized fluid with no internal friction or viscosity, described by density ρ and pressure p.
- Barotropic equation of state: pressure depends only on density, p = p(ρ).
- Shear: a distortion that changes a shape without changing its volume; shearfree means the fluid deforms without such distortion.
- Expansion (Θ) and vorticity (ω_a): how fast the fluid volume grows or shrinks, and how fast it spins locally.
- Conjecture: a claim believed likely true but not yet proven.
- Only the abstract is provided; the proof details, which the text does not include, are needed to judge whether the argument holds. · level: research-level

<details><summary>Original abstract</summary>

A spinning ball of pressured fluid can expand while staying spherical in Newtonian gravity. The shearfree conjecture -- open for over five decades -- claims that this is not possible in General Relativity. We provide three proofs of the full conjecture, which states that every shearfree ($\sigma_{ab} = 0$) perfect fluid with barotropic equation of state $p=p(\rho)$ and $\rho+p\ne0$, must obey $\Theta\omega_a=0$ at every event, where $\Theta$ and $\omega_a$ are the expansion and vorticity. The main obstruction to a proof lay in the fact that successive differentiations of the shear-free constraints introduce ever higher derivatives of $p(\rho)$, leaving no clear way to close the system at finite order. The proofs here circumvent this obstruction via a moving algebraic fold, spatiotemperal integrability at equal density and conserved circulation.

</details>

## Statistical physics

### [Statistical mechanics of the Krebs cycle reversal](https://arxiv.org/abs/2612.18089)
*Sahraoui Chaieb, Romain Attal* · `cond-mat.stat-mech` · arXiv:2612.18089v1 · relevance 0.12

- **In one sentence**: The paper models the Krebs (tricarboxylic acid) cycle as a driven open autocatalytic ring and argues, via large-deviation convexity, a unique steady state and no hysteresis, so that reversal of cycle current is a smooth crossover rather than a nonequilibrium phase transition.
- **In plain words**: The Krebs cycle is a loop of chemical reactions in cells that can run in either direction, and elevated CO2 can flip its direction in a sharp, switch-like way. The authors ask whether this flip is a true phase transition, the kind of sudden change seen when water freezes, using a simplified model of the cycle with feed, leakage and a reducing drive. They report that in this model the reversal is smooth: there is one steady state, no hysteresis (no path dependence when conditions are swept back and forth), and the CO2 level at which the net flow vanishes follows a stated power law in the reducing drive.
- **Why it matters**: It bears on whether a switch-like metabolic change in living cells needs a special mechanism or can arise from smooth changes in a simple driven network. The text does not say how the model compares with measured data on the real cycle, so its relevance to biology is unconfirmed from this text alone.
- **Background needed**: - Krebs (tricarboxylic acid) cycle: a closed loop of reactions in cells that normally burns fuel to make energy; here its net direction can reverse.
- Autocatalytic ring: a loop in which a product helps make more of the loop's own components.
- Nonequilibrium steady state: a stable state maintained by a continuous flow of matter or energy, not by balance.
- Phase transition: an abrupt qualitative change (like melting); a smooth crossover has no such sharp jump.
- Order parameter: a quantity that is zero on one side of a transition and nonzero on the other; here, the cycle current.
- Hysteresis: the system's state depends on its history, so sweeping a control up and down gives different results.
- Large-deviation rate function: a mathematical tool describing how unlikely rare fluctuations are; its convexity is used in the argument.
- Adiabatic elimination: removing a fast-settling variable from the equations by assuming it follows the others quickly. · level: research-level

<details><summary>Original abstract</summary>

A driven chemical cycle can reverse its direction of circulation. We ask whether this reversal is a nonequilibrium phase transition, with the cycle current as the order parameter. An example is the tricarboxylic acid (Krebs) cycle, whose reversal by elevated \COtwo{} can appear switch-like. We model the cycle as an open autocatalytic ring with feed, leakage and a reducing drive. At fixed rates, the convexity of the large-deviation rate function excludes the coexistence of states with opposite cycle currents. This conclusion holds at any coupling strength when a stable slow variable is eliminated adiabatically. Each reductive turn adds one intermediate to the ring. At steady state, the cycle therefore runs reductively when leakage exceeds the feed and oxidatively when the feed exceeds leakage. We prove that the steady state is unique at fixed drive, and a numerical parameter sweep finds a single steady state and no hysteresis. In this model, the reversal is a smooth crossover, not a phase transition. The reaction currents change sign in succession, and the \COtwo{} level at which the cycle current vanishes scales as the $-3/2$ power of the reducing drive.

</details>

### [The $\phi^4$ model with anisotropic quenched disorder](https://arxiv.org/abs/2612.18846)
*Asad Mahdi, Dhrubaditya Mitra* · `cond-mat.dis-nn` · arXiv:2612.18846v1 · relevance 0.08

- **In one sentence**: A replica renormalization-group study of the Landau-Ginzburg φ⁴ model with an anisotropic (direction-dependent) quenched random disorder of finite correlation length, working at one loop and finding a nontrivial fixed point in three dimensions.
- **In plain words**: This paper studies a standard model of how a magnet-like system behaves when it has frozen-in random imperfections that favor certain directions. The authors use a mathematical method that averages over the disorder and tracks how the model's behavior changes at different length scales. They report a set of equations for how the model's parameters flow, and in three physical dimensions they find two stable-or-unstable reference states: a disorder-free one and one where the disorder is nonzero.
- **Why it matters**: The work extends the well-known theory of phase transitions in disordered systems to a case where the disorder breaks isotropy, and it suggests a first-order transition. The text gives only the abstract-level claims, so the strength of that conclusion (the first-order suggestion is stated as inference, not proven) and its connection to specific materials are unclear from this text alone.</ml:parameter>
<parameter name="background">- Phase transition: a sudden change in a system's state, such as water freezing or a magnet losing its alignment.
- φ⁴ (phi-four) model: a standard simplified model of a field with a quartic (fourth-power) self-interaction, used to describe such transitions.
- Quenched disorder: random imperfections frozen into a material that do not change over time, unlike thermal fluctuations.
- Anisotropic: having properties that depend on direction.
- Renormalization group (RG): a method for seeing how a system's description changes when zooming out to larger scales.
- Replica method: a mathematical trick for averaging over random disorder.
- One-loop order: the first level of approximation in a perturbative calculation.
- Fixed point: a set of parameter values where the description no longer changes under zooming out; relevant directions are those that grow away from it.
- Epsilon expansion: a method that starts from an idealized dimension (here four) and expands in the small difference from it.
- First-order transition: a transition with an abrupt jump, like boiling, rather than a gradual change.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

We consider the Landau-Ginzburg $\phi^4$ model with a vector quenched disorder that breaks isotropy, which is statistically restored after self-averaging. We assume that the disorder has a characteristic correlation length. We use replica renormalization group (RG) techniques to study this model. We find that at one loop order additional relevant quartic operators appear. After including these operators in RG scheme, limiting our calculations to one loop, we find a set of beta equations in six dimensional space of parameters. In three physical dimensions these beta equations have two fixed point, one Gaussian, with zero noise and one interacting fixed point where the quenched disorder is non-zero. The interacting fixed point is not accessible by usual epsilon expansion from the Gaussian fixed point in four dimensions. The Gaussian fixed point has three relevant directions while the interacting fixed point has four relevant directions. This suggests that our model has a first order phase transition.

</details>

## Condensed matter

### [Dynamical freezing in static strongly interacting spin systems](https://arxiv.org/abs/2612.18105)
*Ling-Zhi Tang, Rui-Jie Chen, Qi Xie et al.* · `quant-ph` · arXiv:2612.18105v1 · relevance 0.16

- **In one sentence**: The paper reports a time-independent form of dynamical freezing in static, strongly interacting one- and two-dimensional spin chains/lattices, where coherent cancellation of tunneling between virtual paths freezes Néel-state magnetization at a tunable field, with a sinc-like resonance that sharpens with integration time and is proposed for local-field sensing.
- **In plain words**: The paper studies a group of tiny magnets (quantum spins) arranged in a line, where a strong interaction between neighbors locks them into alternating up-down patterns. At a specific tuned magnetic field, the tendency of these patterns to flip is cancelled out, so their magnetization stops changing over time, a "freezing." The authors work out where this freezing happens theoretically and check it numerically for a one-dimensional chain, various other spin models, and a two-dimensional case.
- **Why it matters**: Most interacting many-body systems quickly lose memory of their starting state, so a way to hold or control their dynamics without time-varying drives is of interest for quantum control. The text suggests the freezing could be used to sense weak local fields, but whether that works in practice is not shown beyond the simulations described, and the connection to experiments is not stated.
- **Background needed**: - Spin: a tiny quantum magnet that points up or down; a chain is many spins in a row.
- Néel state: an alternating up-down-up-down pattern of spins.
- Ising interaction: a strong coupling that favors neighbors pointing opposite ways.
- Transverse field: an external field that pushes spins to flip, causing tunneling between patterns.
- Doublet gap: the small energy splitting between two nearly degenerate states; when it closes, the two patterns mix fully.
- Dynamical freezing: suppression of motion so a quantity stays almost fixed, previously known mainly for systems driven by periodic pulses (Floquet systems).
- Sinc-like resonance: a peaked response shaped like sin(x)/x, which becomes narrower with longer measurement time.
- Thermalization: a system settling into a generic, memory-erasing equilibrium. · level: research-level

<details><summary>Original abstract</summary>

Interacting quantum many-body systems typically thermalize and erase initial-state memory, making coherent control of their dynamics a central challenge. Here we uncover a type of dynamical freezing phenomenon in static, strongly interacting spin systems, in sharp contrast to the known emergent-symmetry-induced dynamical freezing in Floquet systems. A strong Ising interaction isolates two N\'eel states, and the coherent destruction of tunneling among virtual paths freezes their magnetization dynamics at a tunable field, where the doublet gap closes. For the one-dimensional transverse-field XXZ chain, we develop an effective perturbation theory on the freezing point and its scaling properties, compared with those determined from the doublet gap and frozen dynamics. Near the freezing point, we demonstrate that a sinc-like resonance in the time-averaged staggered magnetization sharpens with the integration time, enabling the dynamical-freezing-based sensing of local fields. Furthermore, we verify this dynamical freezing phenomenon under various spin Hamiltonians and in two dimensions. These results establish an interaction-assisted, time-independent route to freezing and controlling nonequilibrium quantum many-body dynamics.

</details>

### [Anyon-induced magnetic order: magnetization plateau transitions from chiral spin liquids](https://arxiv.org/abs/2612.18673)
*Mao Koike, T. Senthil, L. Shackleton* · `cond-mat.str-el` · arXiv:2612.18673v1 · relevance 0.15

- **In one sentence**: The paper proposes that a chiral spin liquid in a magnetic field can develop transverse magnetic order once a finite density of its spin-carrying semion excitations forms, modeled by nonrelativistic fermions coupled to a level-two Chern–Simons gauge field, and supports this with DMRG evidence for transverse Néel order on a square-lattice model.
- **In plain words**: The paper asks what happens to an exotic magnetic material, a "chiral spin liquid," when a magnetic field is applied. The field acts like a pressure that fills the material with its spin-carrying particles (called semions), and the authors argue that enough of these particles can make the spins line up in a new ordered pattern. Their evidence comes from a theory model plus large numerical simulations of a square-lattice spin model, which they report as supporting this picture.
- **Why it matters**: It proposes a magnetic counterpart of anyon-induced superconductivity, linking the physics of exotic particles to the magnetization plateaus seen in real magnets. The text does not show how directly this maps onto specific materials, so its experimental relevance is uncertain.
- **Background needed**: - Spin liquid: a magnetic state where the spins stay disordered even at low temperature instead of forming a regular pattern.
- Chiral spin liquid: a spin liquid that breaks mirror symmetry and carries topological order.
- Anyons / semions: exotic quasiparticles that are neither bosons nor fermions; semions pick up a phase of a half-turn when exchanged.
- Chemical potential: the energy cost of adding particles; here a magnetic field plays this role for semions.
- Chern–Simons gauge field: an effective field theory describing topological order and how anyons interact.
- Magnetization plateau: a range of applied field where magnetization stays fixed, often tied to ordered states.
- Transverse Néel order: antiferromagnetic order in which spins alternate direction perpendicular to the field.
- DMRG (density matrix renormalization group): a numerical method for finding ground states of one- and two-dimensional quantum models.
- Structure factor: a measured quantity showing which spin patterns and excitations are present; the square-root onset describes how it turns on at a threshold. · level: research-level

<details><summary>Original abstract</summary>

We study the fate of a chiral spin liquid in a magnetic field, which acts as a chemical potential for its spin-carrying semion excitations. We show that a finite density of semions can induce transverse magnetic order, providing a magnetic analogue of anyon-induced superconductivity. The transition is described by two species of nonrelativistic fermions coupled to a level-two Chern--Simons gauge field, and the two-semion continuum gives a square-root onset in the spin structure factor. We examine how lattice symmetries constrain the magnetic ordering pattern and how interlayer couplings affect the transition. Density matrix renormalization group calculations on a square-lattice spin model give evidence for transverse N\'eel order at finite polarization, supporting anyon-induced antiferromagnetism.

</details>

## Particle physics

### [Exploring the Phase Diagram with Lattice QCD](https://arxiv.org/abs/2612.18300)
*Jana N. Guenther* · `hep-lat` · arXiv:2612.18300v1 · relevance 0.17

- **In one sentence**: A review of recent lattice QCD progress on the QCD phase diagram, focusing on finite-density thermodynamics, fluctuations and correlations of conserved charges, and deconfinement observables.
- **In plain words**: This is an overview of computer simulations that study how matter made of quarks and gluons behaves under extreme heat and density, the conditions found in the early universe and in heavy-ion collisions. The text says recent calculations have become more precise, improving understanding of the transition region where matter changes its state. It does not give specific results in the excerpt provided.
- **Why it matters**: It summarizes where a field that tries to map out how strongly interacting matter changes phase currently stands, which matters for interpreting heavy-ion collision experiments and cosmology. The excerpt is only an abstract, so I cannot say which specific findings are most significant.
- **Background needed**: - QCD (quantum chromodynamics): the theory of the strong force that binds quarks into protons and neutrons.
- Lattice QCD: solving the theory numerically by placing space and time on a grid and running large computer simulations.
- Phase diagram: a map showing which state matter is in (for example, ordinary hadrons or a quark-gluon plasma) at different temperatures and densities.
- Finite density: cases with a nonzero amount of matter per unit volume, which is hard for simulations because of a computational sign problem.
- Conserved charges: quantities such as baryon number that do not change in interactions; their fluctuations serve as probes of the transition.
- Deconfinement: the point where quarks are no longer bound inside particles. · level: research-level

<details><summary>Original abstract</summary>

The lattice-QCD exploration of the QCD phase diagram has advanced considerably in recent years through increas- ingly precise calculations of thermodynamic observables and fluctuations of conserved charges. These developments have improved our understanding of strongly interacting matter at finite temperature and density and provided new insights into the QCD transition region. This overview summarizes recent progress in lattice-QCD studies of the phase diagram, with emphasis on finite- density thermodynamics, fluctuations and correlations of conserved charges, and deconfinement observables.

</details>

### [Dark Matter Polytonality: Signatures of Fractional Self-Interacting Dark Matter on Halo Structure](https://arxiv.org/abs/2612.17819)
*Shahed Shayan Arani, Sandip Roy, Ethan O. Nadler* · `astro-ph.CO` · arXiv:2612.17819v1 · relevance 0.16

- **In one sentence**: The paper proposes fractional self-interacting dark matter (fSIDM), where only a fraction of the dark matter self-interacts, derives a modified Jeans equation for the two-component system, and checks it against two-species N-body simulations and a Draco dwarf galaxy constraint.
- **In plain words**: Dark matter is thought to make up most of the mass of galaxies, but its particles may or may not bump into each other. This paper asks what happens if only some fraction of the dark matter collides while the rest passes through unaffected. The authors build a mathematical model for this mixed case, test it against computer simulations, and use it to re-examine limits from the core of the Draco dwarf galaxy.
- **Why it matters**: If only part of dark matter self-interacts, the inner density profile of galaxies can vary smoothly between cored and cuspy shapes, which would weaken the usual bounds on how strongly dark matter particles interact. The text reports the constraint vanishes for fractions below about 0.4 at 95% confidence, but its broader impact depends on whether the model holds beyond the assumptions stated here.
- **Background needed**: - Dark matter: unseen matter that makes up most of a galaxy's mass; standard models treat it as collisionless (particles never collide).
- Self-interacting dark matter (SIDM): a proposal that dark matter particles scatter off each other, characterized by a cross section per unit mass, sigma/m.
- Cusp vs. core: a cusp is a steeply rising central density; a core is a flatter central region. Logarithmic slope measures how steeply density changes with radius.
- Gravothermal evolution: over time, self-scattering dark matter in a halo can transfer heat inward, forming a core.
- Jeans equation: a standard equation relating density, velocity dispersion and gravity in a self-gravitating system.
- N-body simulation: a computer simulation tracking many particles under gravity.
- Draco: a small satellite galaxy of the Milky Way used to test dark matter models.
- Confidence level (95%): a statistical statement about how certain a bound is. · level: research-level

<details><summary>Original abstract</summary>

Many dark matter (DM) theories allow for non-gravitational interactions between DM particles. Such self-interacting dark matter (SIDM) models are a compelling alternative to collisionless, cold dark matter (CDM). SIDM models are typically characterized by a cross section per unit mass $\sigma/m$, which determines whether inner DM halos thermalize into constant-density cores or retain CDM-like cusps. However, theories of multi-component dark sectors motivate a more general formulation. Here, we propose that a fraction $f_{\rm SIDM}$ of the DM self-interacts appreciably on halo scales, while the remainder is collisionless; we refer to this scenario as fractional self-interacting dark matter (fSIDM). We study the case where the SIDM & CDM species do not appreciably interact with each other and the SIDM component remains in the core-forming phase of gravothermal evolution. We derive the Jeans equation governing fSIDM systems, accounting for the adiabatic gravitational backreaction between the SIDM & CDM components. We validate our predictions against novel two-species $N$-body simulations run with GIZMO, finding that halo density and velocity dispersion profiles agree at the $\lesssim 10\%$ level. We show that inner halo structure is sensitive to both $f_{\rm SIDM}$ and $\sigma/m$. In particular, for $f_{\rm SIDM} \lesssim 0.6$ ($f_{\rm SIDM} \gtrsim 0.6$) the logarithmic slope of the total density profile at $100~\mathrm{pc}$ is steeper (shallower) than $-1/2$; thus, varying $f_{\rm SIDM}$ yields inner density profiles that smoothly interpolate between cored and cuspy solutions. Using this framework, we recast an SIDM bound from the inner density of the Draco dwarf galaxy into a conservative two-dimensional fSIDM constraint, finding that upper limits on $\sigma/m$ from core formation vanish for $f_{\rm SIDM} \lesssim 0.4$ at $95\%$ confidence.

</details>

## Nuclear physics

### [Thermal dilepton production rate at next-to-leading order in the quark-gluon plasma](https://arxiv.org/abs/2612.18016)
*Shouxing Zhao, Min He* · `nucl-th` · arXiv:2612.18016v1 · relevance 0.13

- **In one sentence**: A next-to-leading-order (O(alpha_s)) perturbative calculation of thermal dilepton production at finite spatial momentum in the quark-gluon plasma, recast in a microscopic kinetic scattering picture where virtual corrections are cut into 3-to-2 tree-level amplitudes and infrared divergences cancel against a fictitious gluon mass.
- **In plain words**: The paper studies how a hot soup of quarks and gluons, the quark-gluon plasma that existed in the early universe and is recreated in heavy-ion collisions, emits pairs of leptons (such as electron-positron pairs). The authors compute the next-order correction to this emission rate by treating it as a sequence of elementary particle collisions. Their numerical results agree with earlier calculations made with a different mathematical method, which the authors present as an independent check.
- **Why it matters**: Dilepton emission is one of few signals that escape the hot plasma unchanged, so accurate rates matter for interpreting heavy-ion experiments. The text presents the work mainly as an independent verification and a more transparent physical picture; it does not claim new physical results beyond agreement with prior work.
- **Background needed**: - Quark-gluon plasma: a state of matter where quarks and gluons are not confined inside protons and neutrons, formed at extreme temperatures.
- Dilepton: a lepton and its antiparticle, e.g. an electron and positron, produced in the plasma; leptons interact weakly with the medium, so they carry information out.
- Emission rate / spectral function: how often such pairs are produced at a given energy and momentum.
- Perturbative expansion in the strong coupling (alpha_s): calculating in powers of a small number; next-to-leading order means including the first correction term.
- Virtual vs. real contributions: real ones are emitted particles; virtual ones are quantum corrections that do not appear as free particles but still change the rate.
- Infrared divergence: a mathematical infinity from very soft or long-wavelength effects; here it is regulated with a fictitious gluon mass and shown to cancel.
- Imaginary-time formalism: a standard mathematical framework for finite-temperature field theory, used for the earlier results being compared against. · level: research-level

<details><summary>Original abstract</summary>

We present a next-to-leading-order (NLO, $\mathcal{O}(\alpha_s)$ in the strong coupling) perturbative calculation of the thermal dilepton production rate at finite spatial momentum in the quark-gluon plasma from the perspective of a microscopic kinetic scattering approach. Supplementing the real NLO contributions from standard tree-level diagrams, we identify a type of virtual NLO contributions to the rate arising from the interferences between the $2\to1$ leading-order (LO) diagram and its one-loop vertex/self-energy corrections. These virtual diagrams are then "cut" into $3\to2$ scattering amplitudes and thereby the interferences are recast to the full tree level. Both real and virtual NLO contributions are thus formulated in terms of tree-level amplitudes that are evaluated with pure vacuum Feynman rules, while the medium effects are all taken care of by appropriate thermal factors, making the microscopic dilepton production mechanism physically rather transparent. The involved infrared divergences, which are regulated by introducing a fictitious gluon mass, are explicitly demonstrated to cancel out between real and virtual contributions, yielding the infrared-finite NLO rates expressed in terms of two-dimensional integrations over parton energies. Our numerical results for the electromagnetic spectral function and dilepton production rate show good agreement with previous results obtained within the imaginary-time formalism of thermal field theory. This work provides an independent verification of the NLO thermal dilepton production rate and elucidates its underlying microscopic production mechanism via elementary scattering processes.

</details>

### [Probing high-mass hyperon resonances with the $K^{-}p \to \bar{K}_{2}^{*0}(1430)n$ reaction](https://arxiv.org/abs/2612.18164)
*Xiao-Yun Wang, Jing Zhang* · `nucl-th` · arXiv:2612.18164v1 · relevance 0.07

- **In one sentence**: An effective-Lagrangian study of K⁻p → K̄₂*⁰(1430)n that tests whether four candidate high-mass hyperon resonances carry J^P = 1/2⁻ or 3/2⁺, using cross-section and polarization fits, SDME predictions and a 2→3 Dalitz extension.
- **In plain words**: Physicists studied a particle reaction in which a negatively charged kaon hits a proton and produces a K-bar tensor meson and a neutron. The aim was to see whether heavy, short-lived particles called hyperon resonances appear along the way, and what their spin and parity might be. Fitting the model to existing cross-section and polarization data, the authors found that the total cross section is better described when those intermediate particles are included, but two spin assignments give very similar cross sections.
- **Why it matters**: Polarization measurements, which track how the spins of the produced particles line up, differ noticeably between the two spin scenarios even when the overall rate does not, so they could help pin down the quantum numbers of these heavy particles. The authors state that the current data are too imprecise to settle the question, so they call for more precise measurements; the work is a model-based study and its broader significance is not established by the text.
- **Background needed**: - Hyperons are heavier cousins of protons and neutrons that contain a strange quark; "resonances" are very short-lived excited states seen as bumps in measured data.
- Quantum numbers J^P describe a particle's total spin (J) and parity (P, its mirror-behavior sign); here the two options are 1/2⁻ or 3/2⁺.
- A cross section is the effective target size for a reaction, measured as a function of energy and angle.
- Effective Lagrangian approach: a model that builds interactions from symmetry-based terms with adjustable coupling strengths, fitted to data.
- s-channel and t-channel describe two ways the reaction can proceed: via an intermediate particle formed at the total collision energy, or via particle exchange between the incoming and outgoing particles.
- Spin-density matrix elements (SDMEs) are numbers describing how spins are aligned in the final state, extracted from angular distributions.
- A Dalitz analysis examines how the energy is shared among three final-state particles in a 2→3 process. · level: research-level

<details><summary>Original abstract</summary>

In this work, we employ an effective Lagrangian approach to examine the production mechanism of the reaction $K^{-}p \to \bar{K}_{2}^{*0}(1430)n$ and the role of intermediate high-mass hyperon resonances. Specifically, by performing a combined fit to the cross-section and polarization data for this reaction, we investigated two alternative scenarios with a common spin-parity assignment, $J^P=1/2^-$ or $J^P=3/2^+$, for all four candidate resonances, namely $\Sigma(3000)$, $\Sigma(2620)$, $\Sigma(2455)$, and $\Lambda(2585)$. We also calculate the spin-density matrix elements (SDMEs) of the final-state tensor meson. Finally, we extend the $2\to2$ scattering process to a $2\to3$ Dalitz analysis. Our results show that including the $s$-channel resonances improves the description of the measured total cross section, while the $t$-channel contribution dominates at forward angles. The two scenarios yield very similar cross sections, whereas several SDMEs show appreciable differences. This indicates that polarization observables are sensitive to the spin structure and can provide key information for distinguishing between the two spin-parity assignments and for further constraining the quantum numbers of the intermediate baryon resonances. However, the limited precision of the available data for $K^{-}p \to \bar{K}_{2}^{*0}(1430)n$ restricts our ability to determine the properties of the intermediate resonances and the associated physical quantities. Therefore, more precise measurements of this reaction would be highly desirable.

</details>

## Quantum information and computing

### [Additive Combinatorics and Quantum Information Theory](https://arxiv.org/abs/2612.18993)
*Jop Bri\"et, Davi Castro-Silva, Arkopal Dutt et al.* · `quant-ph` · arXiv:2612.18993v1 · relevance 0.29

- **In one sentence**: A survey of two-way links between quantum information theory and additive combinatorics, covering structural theorems and higher-order Fourier analysis applied to quantum testing and learning, average-case complexity, de-quantization, and structure-versus-randomness decompositions.
- **In plain words**: This is a review paper about how two mathematical fields, one studying quantum computers and information and the other studying patterns in sets of numbers and how they add up, have increasingly borrowed ideas from each other. It describes the connections rather than reporting one new experiment. The text provided is only the abstract, so it does not give the specific results or methods covered in detail.
- **Why it matters**: The field is growing, and the survey is meant to make these links accessible to researchers in both areas. The text does not say what practical impact these links will have, so that remains open.
- **Background needed**: - Quantum information theory: the study of how quantum systems can store, process and transmit information, including quantum computers.
- Additive combinatorics: a branch of mathematics about how sets of numbers or group elements behave under addition, and what structure forces patterns to appear.
- Fourier analysis: breaking a function into simple waves or frequencies; higher-order versions apply to more complex patterns.
- Learning and testing: deciding whether an unknown object has a property, or inferring it from examples, using limited queries.
- De-quantization: finding classical algorithms that match the speed of a quantum algorithm for a given problem.
- Structure-versus-randomness: splitting an object into a patterned part and a random-looking part. · level: research-level

<details><summary>Original abstract</summary>

In recent years, deep connections have emerged between quantum information theory and additive combinatorics, yielding new algorithms and mathematical insights in both fields. We survey these bidirectional connections, highlighting the interplay of structural theorems and higher-order Fourier analysis with quantum testing and learning, average-case complexity, de-quantization, and structure-versus-randomness decompositions.

</details>

### [PanDEMonium: Parallel Perturbed Detector Error Models for Fast and Accurate Decoding in Quantum Error Correction](https://arxiv.org/abs/2612.17800)
*Nicholas S. DiBrita, Ben Lindenbaum, Jason Ludmir et al.* · `quant-ph` · arXiv:2612.17800v1 · relevance 0.19

- **In one sentence**: PanDEMonium runs K perturbed, seeded copies of any belief-propagation-family decoder in parallel on the detector error model priors and returns the first correction that satisfies the syndrome, reducing iterations across bivariate-bicycle, surface, and color codes.
- **In plain words**: Quantum computers make errors, and a classical computer has to work out which fixes to apply, fast enough to keep up with the hardware. This paper proposes a way to run several slightly different versions of an existing fast decoding method at the same time, and to accept whichever one first produces a valid fix. The authors report fewer iterations and similar or lower error rates across several code families, including checks on data from two real quantum computers.
- **Why it matters**: Decoding speed is a practical bottleneck for quantum error correction, since errors build up while the decoder works. The approach is a general wrapper, so it may apply to other decoders in this family, but the text reports only simulations and a small set of hardware syndromes, so its practical impact is not yet established.
- **Background needed**: - Quantum error correction: spreading one logical bit of information over many physical qubits and measuring "syndromes" (parity checks) to detect errors without reading the data directly.
- Decoder: the classical algorithm that takes syndromes and outputs a correction.
- Belief propagation (BP): an iterative message-passing method for estimating likely errors; fast but can converge slowly or loop.
- Detector error model (DEM): a probabilistic description of which errors trigger which checks; its "priors" are the assumed error probabilities.
- Iterations and logical error rate (LER): iterations measure decoder work; LER is the fraction of rounds where the encoded information is still corrupted after correction.
- Relay-BP, BP+OSD, GARI: more accurate decoders built on BP, which are slower because they run extra serial steps.
- Seeded perturbation: slightly changing the assumed error probabilities using a fixed random seed so each parallel copy explores differently. · level: research-level

<details><summary>Original abstract</summary>

Quantum error correction needs a classical decoder that keeps pace with the hardware, so that errors do not accumulate while qubits wait for corrections. Belief propagation (BP) decoders are fast, but on many codes they converge slowly or get trapped in cycles, and their accurate variants, Relay-BP and BP+OSD, fix this with serial work that lengthens decoding. This work presents PanDEMonium, which makes any BP-family decoder embarrassingly parallel: it runs K unmodified copies of the decoder, each initialized with its own seeded perturbation of the detector error model (DEM) priors, and returns the first correction that satisfies the syndrome. Across bivariate-bicycle, surface, and color codes, PanDEMonium reduces BP's mean iterations by 65% and its logical error rate from 7% to 3% per round, and it reduces the iterations of Relay-BP and BP+OSD by 47-65% and 64% at an equal or lower logical error rate (LER). It also speeds up GARI, which already races decoders in parallel, by 16% at a similar LER. These gains hold under iteration limits, at reduced precision, and on syndromes measured on IQM and Quantinuum quantum computers. PanDEMonium's code and data are available at https://github.com/positivetechnologylab/PanDEMonium.

</details>

## Optics and atomic physics

### [Laser Background Suppression in High-NA Resonant Dark-Field Microscopy through Controlled Pupil Underfilling](https://arxiv.org/abs/2612.18968)
*Fabian Maier, Martin Kernbach, Andreas W. Schell* · `physics.optics` · arXiv:2612.18968v1 · relevance 0.12

- **In one sentence**: A vectorial end-to-end model of a high-NA crossed-polarization resonant dark-field microscope shows that high-angle plane-wave components from the outer objective pupil dominate the cross-polarized laser leakage, and that deliberately underfilling the pupil by decollimating the excitation beam suppresses that leakage, with a reported roughly tenfold gain in fitted peak-to-background ratio for gold nanorods on glass in the authors' alignment.
- **In plain words**: Scientists who study tiny light sources, such as single quantum emitters, often need to see a faint glow at the same colour as the laser that excites it, which is hard because the laser is much brighter. This paper builds a detailed computer model of a microscope that blocks the laser using polarization (the orientation of light's wave), and finds that the sharpest, most steeply angled light rays from the edge of the lens are what leak the laser through. The authors then show that slightly widening the beam so it fills less of the lens reduces that leak, and in their gold-nanorod experiments this gave roughly a tenfold better signal-to-background ratio.
- **Why it matters**: Cleaner rejection of laser light is a practical bottleneck for resonant optical measurements of solid-state quantum emitters, so a simple alignment change that helps could make these experiments more robust. The reported gain applies to the authors' specific alignment and sample, and the text does not show how well it transfers to other setups or emitters.
- **Background needed**: - Resonant excitation: the laser is tuned to the same wavelength the emitter emits at, so the laser must be filtered out from the much weaker signal.
- Crossed polarization: the excitation and detection light are polarized at right angles, so ideally only light that has been changed by the sample gets through.
- Numerical aperture (NA): a measure of how steeply a lens collects or focuses light; high NA means steep angles, which tend to scramble polarization.
- Objective pupil: the circular opening of the lens; "underfilling" means the beam covers only part of it, which limits the steepest rays.
- Decollimation: slightly changing the beam so it is no longer parallel, which alters how it fills the lens.
- Single-mode vs multimode fiber: the fiber acts as a spatial filter; the paper's gain is reported with multimode-fiber detection.
- Peak-to-background ratio: how strong the emitter signal is compared with the leftover laser glare. · level: research-level

<details><summary>Original abstract</summary>

Resonant spectroscopy of solid-state quantum emitters typically requires rejection of laser light at the same wavelength as the desired optical signal. Polarization-based confocal dark-field microscopy addresses this problem by employing crossed polarizations for excitation and detection. At high numerical aperture, however, part of the excitation laser light is converted into the nominally dark detection polarization and therefore limits laser rejection. Here we develop an end-to-end vectorial model that tracks the excitation laser through the complete high-NA resonant dark-field microscope. The model reproduces the background and identifies high-angle plane-wave components from the outer objective pupil as its dominant source. Guided by the model, we introduce geometric laser suppression by controlled decollimation of the excitation beam. In the optimal operating regime, the objective pupil is underfilled, reducing the effective excitation numerical aperture and suppressing the generation of cross-polarized background before fiber filtering. Experiments with gold nanorods on glass support the predicted operating regime and show an approximately one-order-of-magnitude increase in the fitted peak-to-background ratio with multimode-fiber detection in the present alignment. These results provide a practical route to more robust resonant dark-field operation and a quantitative framework for optimizing high-NA crossed-polarization microscopes.

</details>

### [A promising highly charged ion clock based on an orbital crossing in plutonium](https://arxiv.org/abs/2612.18042)
*Anastasia Borschevsky, I. Agust\'in Aucar, Ephraim Eliav et al.* · `physics.atom-ph` · arXiv:2612.18042v1 · relevance 0.11

- **In one sentence**: A theoretical proposal for an optical clock based on a highly charged plutonium ion (Pu11+), using a narrow transition from an orbital crossing between the 5f5/2 and 6p3/2 levels, with predicted clock and logic transitions at 1012 nm and 637 nm and an extreme-ultraviolet scheme for identifying the transition.
- **In plain words**: Atomic clocks keep time by counting the very fast, very regular frequency of light absorbed by atoms. This paper proposes a new kind of clock using a plutonium ion that has lost 11 of its electrons, chosen because two of its energy levels cross in a useful way. The authors use detailed atomic calculations to predict the light wavelengths involved, examine possible sources of error, and suggest an experiment in an electron-beam ion trap to find the transition first.
- **Why it matters**: Optical clocks are among the most precise measuring devices, and the text argues that this ion's simple structure, long-lived spin-zero isotopes and low sensitivity to outside disturbances make it a strong candidate. Its enhanced sensitivity to changes in the fine-structure constant and to violations of local Lorentz invariance could, in principle, help test physics beyond the Standard Model; the text presents this as a prediction, not a demonstrated result.
- **Background needed**: - Optical clock: a clock that ticks at optical (visible or near-visible) light frequencies, far faster than microwave clocks, so it can resolve much finer time or energy differences.
- Highly charged ion: an atom stripped of many electrons, which changes its internal energy levels and makes it less affected by stray electric and magnetic fields.
- Orbital crossing: a situation where two electron energy levels from different orbital shapes come to similar energies, which can produce unusually narrow transitions.
- Clock and logic transition: the clock transition is the one whose frequency is measured; the logic transition is a second line used to read out the ion's state indirectly.
- Fine-structure constant: a dimensionless number (about 1/137) setting the strength of electromagnetic interaction; testing whether it changes over time is a probe of new physics.
- Local Lorentz invariance: the principle that physical laws look the same in all directions and for all constant velocities; violations would signal new physics.
- Extreme-ultraviolet spectroscopy: measuring very short-wavelength light emitted or absorbed by ions, used here to locate the transition.
- Electron-beam ion trap: a device that holds highly charged ions using electric and magnetic fields and an electron beam.
- Theoretical proposal: the results are calculated predictions and have not yet been measured in an experiment, according to the given text. · level: research-level

<details><summary>Original abstract</summary>

We propose a highly charged ion optical clock based on the $5f_{5/2}$-$6p_{3/2}$ orbital crossing in Pu$^{11+}$. Using state-of-the-art atomic theory, we predict a narrow clock transition at 1012 nm and a logic transition at 637 nm, and investigate various possible sources of systematic effects. We also propose a scheme for identifying the clock transition using extreme-ultraviolet spectroscopy in an electron-beam ion trap. Simple electronic structure, availability of long-lived spin-zero isotopes, and low sensitivity to external perturbations, combined with enhanced sensitivity to variations in the fine-structure constant and violations of local Lorentz invariance, make Pu$^{11+}$ a particularly promising candidate for a high-precision optical clock and for searches for physics beyond the Standard Model.

</details>

## Fluids and plasma

### [Application of the FLIPEC, free-boundary, 2D equilibrium code to the interpretation of tokamak discharges with plasma flows and anisotropy](https://arxiv.org/abs/2612.18700)
*Sergio Garc\'ia Herreros, Luis Ra\'ul S\'anchez Fern\'andez* · `physics.plasm-ph` · arXiv:2612.18700v1 · relevance 0.11

- **In one sentence**: Uses the free-boundary equilibrium code FLIPEC to study how toroidal plasma flows and pressure anisotropy reshape tokamak equilibria, with a KSTAR-focused flow study and early work toward an anisotropic curvilinear Grad-Shafranov-Bernoulli formulation.
- **In plain words**: Tokamaks are donut-shaped machines that confine very hot plasma with magnetic fields, and their equilibrium shape is usually computed assuming the plasma is not flowing and has equal pressure in all directions. This work relaxes those assumptions: for the KSTAR tokamak it finds that plasma spinning around the torus lowers the plasma current and volume and pushes the plasma and its X-point outward, and that actively controlling the current can prevent the volume loss. The author also reports progress on extending the code to handle pressure that differs by direction, but that part is described as still being implemented.
- **Why it matters**: Plasma rotation and directional pressure are present in real fusion experiments, so equilibrium models that ignore them may misread measurements; the text offers a simple force-balance model that predicts the outward shift from a Mach number, which could help interpret such discharges. The text does not show how large these effects are relative to measurement uncertainty, so their practical significance is unclear from this summary alone.
- **Background needed**: - Tokamak: a magnetic-confinement fusion device shaped like a donut, holding plasma (ionised gas) at very high temperature.
- MHD equilibrium: the balance between magnetic forces and plasma pressure that sets a stable plasma shape.
- Free-boundary code: computes the plasma shape given the external coils, rather than assuming a fixed outer wall.
- X-point: a point in the magnetic field where field lines cross, marking the edge of the confined plasma.
- Toroidal flow and Mach number: plasma moving around the donut's ring direction; the sonic Mach number is the flow speed divided by the sound speed.
- Pressure anisotropy: pressure that differs along different directions, often produced by heating beams or radio-frequency heating.
- Grad-Shafranov equation: the standard equation describing axisymmetric equilibrium; the Bernoulli variant adds flow effects.
- KSTAR: a Korean superconducting tokamak. · level: research-level

<details><summary>Original abstract</summary>

The calculation of MHD equilibrium configurations for tokamak plasmas is routinely performed for these fusion devices. Such calculations are usually performed under the assumption of negligible plasma flows and isotropic pressure. Nevertheless, plasma flows have been reported in various tokamaks, originating from external (NBI heating, biasing, etc.) or internal sources (transport barriers, intrinsic rotation). On the other hand, equilibrium reconstructions have shown that pressure anisotropy can be present during heating processes using sources like NBI or ICRH. My research focuses on these two phenomena. First, making use of the free-boundary code, FLIPEC, I present a study of the impact of toroidal flows on the plasma equilibrium for the KSTAR tokamak. Toroidal flows cause a decrease in plasma current and volume, as well as an outward displacement of the plasma and the X-point. Active control of the plasma current prevents volume loss and the vertical displacement of the X-point. A simple model for the toroidal force balance has been devised and checked, predicting the outward displacement based on the toroidal sonic Mach number $M_t^{c_s}$. Different rotation profiles have been studied, especially to investigate the rotation reversal observed in KSTAR and other tokamaks. Then, work to expand FLIPEC's capabilities has been started. Theoretical progress has been made to reach a curvilinear form of the Grad-Shafranov-Bernoulli system of equations with anisotropic pressure. This new system has been adapted for FLIPEC and its implementation has commenced to allow for future anisotropy studies.

</details>

### [Generation of Vortex Beams with Multiple Topological Charge Modes](https://arxiv.org/abs/2612.18005)
*Xiaofei Li, Yuanyuan Liu, Ting Xiao et al.* · `physics.plasm-ph` · arXiv:2612.18005v1 · relevance 0.11

- **In one sentence**: A proposed target-design scheme, tested with three-dimensional particle-in-cell simulations, uses a multi-ring plasma "light fan" to turn an incident Gaussian laser into a vortex beam carrying several orbital angular momentum modes, and reports reduced stimulated Raman scattering relative to a Gaussian beam at the same power.</one_liner>
<parameter name="plain">Laser light can be shaped into a spiral-shaped beam, like a corkscrew of light, that carries a twist called orbital angular momentum. This paper proposes shaping such a beam by bouncing a normal laser off a plasma target that is cut into concentric rings of different thickness. In simulations, the reflected light carried several twist levels at once, and more rings gave more control over which levels appeared.
- **Why it matters**: The authors report that the twisted beam suppressed stimulated Raman scattering, a loss process that disrupts laser-driven plasma experiments, compared with a plain Gaussian beam at the same power. This is a simulation-only study, so the result is not yet confirmed by experiment, and whether the effect holds in real setups is unknown from the text.
- **Background needed**: - Gaussian beam: an ordinary laser beam with a smooth, bell-shaped intensity profile.
- Vortex beam: a beam whose wavefront twists around its axis like a corkscrew; the number of twists is the "topological charge."
- Orbital angular momentum (OAM): the rotational "spin" a twisted beam carries around its axis; different twist levels are called OAM modes.
- Plasma: a hot, ionized gas, here used as a reflecting mirror for intense laser light.
- Particle-in-cell (PIC) simulation: a computer method that tracks many charged particles and fields to model plasma behavior.
- Stimulated Raman scattering: a laser-plasma instability in which incoming light scatters off plasma waves, losing energy and degrading the experiment. · level: research-level

<details><summary>Original abstract</summary>

Vortex beams with a spatial topological structure and multiple orbital angular momentum (OAM) modes have attracted considerable attention in laser-plasma interactions. Here, we propose a scheme that uses a multi-ring plasma light fan to generate vortex beams with multiple topological charge modes. Modulating the target thickness and partitioning it radially into rings controls the phase of the incident Gaussian beam across different radial regions. We used three-dimensional particle-in-cell simulations to examine the generation and propagation of the resulting beam. We find that the plasma light fan converts the incident Gaussian beam into a vortex beam containing multiple topological charge modes, with pronounced azimuthal modulation and a broad OAM spectrum. Increasing the number of rings introduces additional topological charge modes into the reflected light, enabling flexible control over the OAM mode composition. Under the same incident power, the vortex beam with a broad OAM spectrum markedly suppresses the stimulated Raman scattering signal relative to a Gaussian beam. This approach generates and controls high-intensity vortex beams with multiple topological charge modes directly through target design, and offers a route to suppressing laser-plasma instabilities using the OAM degree of freedom.

</details>

## Biological physics

### [From single junctions to networks: margination of rigid particles in blood flow in a low-cost biomimetic microvascular network-on-a-chip](https://arxiv.org/abs/2612.18283)
*Mehdi Abbasi, Marc Leonetti* · `cond-mat.soft` · arXiv:2612.18283v1 · relevance 0.05

- **In one sentence**: A low-cost, rounded-channel microfluidic network mimicking arteriolar branching and venular merging is used with YOLO-based particle tracking to show that rigid-particle margination depends on network junctions and peaks near 20% hematocrit.
- **In plain words**: Blood cells and tiny drug carriers do not drift evenly through blood vessels; they tend to push toward the vessel walls. This paper builds a small, cheap chip with branching channels shaped like real tiny blood vessels, and uses a deep-learning tool to track particles flowing through it. The authors report that the pushing toward the walls builds up at each branching point, drops at each point where streams rejoin, and is strongest at a moderate red-cell concentration of about 20 percent.
- **Why it matters**: Most lab studies of this wall-pushing effect use single straight channels, so the finding that network junctions change the pattern matters for designing drug carriers that must travel through connected vessels. The text does not establish how well the chip matches living tissue, so its relevance to in vivo behaviour is a reasonable expectation rather than a demonstrated result.
- **Background needed**: - Margination: the tendency of particles in blood flow to migrate toward vessel walls, away from the fast-moving centre.
- Hematocrit: the fraction of blood volume occupied by red blood cells; 20 percent means about one-fifth of the volume.
- Cell-free layer: the thin plasma region near a vessel wall where red cells are sparse.
- Microfluidics: technology that manipulates tiny volumes of fluid in micron-scale channels, often on a chip.
- Arterioles and venules: small arteries and veins where vessels branch (diverge) and merge (converge).
- Bifurcation and confluence: points where one channel splits into two, or two merge into one.
- YOLO: a fast deep-learning object-detection method, here used to locate and follow particles in video.
- Margination index and velocity ratio: summary measures of how strongly particles sit near walls and how their centre and wall speeds compare. · level: intermediate

<details><summary>Original abstract</summary>

Margination---the lateral migration of particles toward vessel walls---governs the transport of circulating cells and drug carriers in the microcirculation, yet most microfluidic studies remain limited to single straight channels with rectangular cross section that lack the geometry and the connected topology of real vascular networks. Here, we present a low-cost biomimetic microfluidic platform with rounded cross-sections that combines a diverging arteriolar network and a converging venular network with physiological junction spacing. We integrated tunable multispectral illumination with a YOLO-based deep learning model for automated particle tracking, enabling us to quantify rigid particle margination in red blood cell suspensions across reservoir hematocrits from 5 per cent to 40 per cent. We find that margination develops non-uniformly across the network: the margination index increases monotonically along successive arteriolar bifurcations but drops at each venular confluence, where streamline mixing resets the cell-free layer. Velocity analysis reveals that near-wall and centreline particle speeds respond differently to hematocrit depending on local branch geometry, with the velocity ratio Vc/Vw decreasing from 4 to 1.5 as hematocrit rises. Optimal margination occurs at an intermediate hematocrit of approximately 20 per cent, reflecting a competition between steric expulsion from the red blood cell core and viscous damping at high cell concentrations. These results demonstrate that network topology modulates margination in ways that single-channel models cannot capture, with implications for the design of particulate drug carriers and the interpretation of cell transport in vivo.

</details>

## Climate, atmosphere and Earth

### [FourKoopNet: Learning Reusable Representations of Weather Dynamics with Koopman Evolution](https://arxiv.org/abs/2612.17825)
*Liu Zai, Iraklis Klampanos* · `cs.LG` · arXiv:2612.17825v1 · relevance 0.12

- **In one sentence**: FourKoopNet extends the FourCastNet neural weather model with a Koopman-theory latent-evolution layer that can forecast at any time within 48 hours, and tests whether the resulting latent representation can be reused for longer leads and for climate-class information.
- **In plain words**: Weather forecasting AI models are usually trained to predict one fixed time ahead, even though the atmosphere changes continuously. This paper describes a model that compresses the local weather state into a hidden vector, moves that vector forward in time with a simple linear rule, and then decodes it into a forecast, so it can predict any moment in the next 48 hours. The authors report that it handles in-between times better than linear interpolation for fast-changing variables such as geopotential and wind.
- **Why it matters**: Reusable internal representations of weather trends could make forecasting models cheaper to adapt to new lead times and tasks, which matters for medium- and longer-range prediction. The text reports only modest gains (a small advantage over FourCastNet for subseasonal leads, and a slight accuracy cost at short leads), so its practical significance is uncertain and would need checking against more extensive evaluation.
- **Background needed**: - Forecasting model: a neural network trained to predict future weather fields from current ones.
- FourCastNet: an existing deep-learning weather model that this work builds on.
- Koopman theory: the idea that a nonlinear system can be described as evolving linearly in a suitably chosen set of features of its state.
- Latent vector: a compressed numerical summary of the weather state inside the model.
- Lead time: how far ahead a forecast predicts.
- Subseasonal-to-seasonal: forecasts from about two weeks to a few months ahead.
- Anomaly correlation coefficient (ACC): a score of how well forecasts match observed departures from average conditions; higher is better.
- Geopotential and wind: standard atmospheric variables; geopotential describes pressure-height structure. · level: research-level

<details><summary>Original abstract</summary>

Deep learning weather models are usually trained to forecast at one fixed lead time, while the real atmosphere changes continuously. The learned weather trend also remains in their weights, with no mechanisms to encode it in latent space, making it hard to reuse both at other lead times and for other weather-related tasks. We present FourKoopNet, a model that can forecast any moment within the next $48\,\text{hours}$. We extend an existing model, FourCastNet, with a layer based on Koopman theory, according to which a nonlinear system evolves linearly in a space of suitable features of its state. For each area, the encoder stores the local weather trend in a latent vector, the Koopman evolution layer moves this latent forward in time, and the decoder turns it into forecasts. We train the model on weather data $6\,\text{hours}$ apart, and test it at the hours in between. We then retrain only the decoder to forecast up to $44$ days ahead, and separately add knowledge of climate classes to the latent. At the hours in between, FourKoopNet loses less skill than linear interpolation for quickly changing variables, such as geopotential and wind. For unrolling into subseasonal-to-seasonal leads, it has a small advantage over FourCastNet from day $2$--$5$ to day $15$. For the other task, knowledge of climate classes can be transferred to the latent, with a change in anomaly correlation coefficient (ACC) of at most $0.001$. In exchange, at short leads its ACC is $0.3\%$ to $2.1\%$ lower than that of FourCastNet. These results suggest that a latent that holds the weather trend can be reused both at other lead times and for other tasks.

</details>

### [A Machine Learning Post-processor to Mitigate Displacement Errors in Ensemble Quantitative Precipitation Forecasts](https://arxiv.org/abs/2612.17418)
*Tyreek Frazier, Aniruddha Pathak, William A Gallus Jr et al.* · `physics.comp-ph` · arXiv:2612.17418v1 · relevance 0.11

- **In one sentence**: A machine-learning post-processor trained on MODE precipitation-object attributes and near-storm environment variables corrects centroid displacement errors in HREF ensemble QPF, evaluated in real time during the 2024 FFaIR experiment.
- **In plain words**: Forecast models often predict heavy rain in roughly the right amount but in the wrong place, which matters for flash-flood warnings. This study used a machine-learning tool, trained on past storm cases from 2018 to 2023, to nudge the predicted rain areas toward where the rain actually fell. It reports that the adjusted forecasts were, on average, about 46 km closer in location than the original ensemble, and ran the method in real time during a 2024 flash-flood test.
- **Why it matters**: Location errors of a few tens of kilometers can decide whether a town gets flooded or not, so a practical correction for them is useful for flood forecasting. The text reports improved location and some reliability gains, but it also says the critical success index scores were similar to the original forecasts, so the benefit is mainly in placement rather than overall skill.
- **Background needed**: - QPF (quantitative precipitation forecast): a prediction of how much rain will fall in an area.
- Ensemble: a set of forecast runs with slightly different starting conditions or model settings, used to show a range of outcomes.
- Convection-allowing model: a weather model fine enough (a few km grid) to represent individual thunderstorms directly.
- MODE (Method for Object-based Diagnostic Evaluation): a tool that treats rain areas as distinct objects and measures their size, shape, and location errors.
- Centroid displacement: the distance between the center of a forecast rain object and the center of the observed one.
- HREF (High-Resolution Ensemble Forecast): a US ensemble of high-resolution convection-allowing models.
- Probability-matched mean and probability of exceedance: ways of summarizing an ensemble into a single rain map or a map of the chance of exceeding a rain amount.
- CSI (critical success index): a score of how well forecast rain areas overlap observed ones, penalizing misses and false alarms.
- Machine-learning post-processing: statistical correction of raw model output using patterns learned from past cases. · level: research-level

<details><summary>Original abstract</summary>

Ensembles comprised of convection-allowing models have been shown to improve forecasts of heavy rain with warm-season convection. Although these ensembles improve the skill of quantitative precipitation forecasts (QPF), spatial displacement errors of precipitation remain problematic, especially in critical scenarios such as flood prediction. The present research aims to reduce spatial displacement errors in QPF through machine learning tools that use precipitation object attributes and near-storm environment parameters to predict precipitation centroid locations. Using the Method for Object-based Diagnostic Evaluation (MODE), precipitation object errors in High-Resolution Ensemble Forecast (HREF) members were characterized for 382 mesoscale convective events occurring in the warm seasons from 2018-2023. The MODE data and near-storm environment parameters were used to create a machine learning (ML)-based post-processor to correct displacement errors within the HREF ensemble. The ML-based post-processor was run in a pseudo-operational mode in real-time as part of the 2024 Flash Flood and Intense Rainfall (FFaIR) experiment. Probability-matched mean and probability of exceedance forecasts were generated and evaluated subjectively and objectively. The average precipitation centroid displacement error for the post-processed QPF ensemble improved by 46 km relative to the average displacement error of the original ensemble. When compared to the best HREF member, the NSSL 12z, the ensemble average improved by 19 km. The post-processed QPFs showed improved reliability compared to the HREF at several intensity thresholds. The critical success index of the probability-matched mean forecasts created for FFaIR showed similar performance between those derived from the original HREF QPF and those derived from the post-processed QPF.

</details>

## Cosmology

### [Dark Matter Production during Pauli-Blocked Seesaw Cosmology](https://arxiv.org/abs/2612.17544)
*Catarina Cosme* · `hep-ph` · arXiv:2612.17544v1 · relevance 0.13

- **In one sentence**: This paper computes how a heavy real-scalar Higgs-portal dark matter candidate is produced during a Pauli-blocked seesaw reheating phase, where a scalar population feeds energy into the Standard Model via right-handed neutrinos, and compares the resulting relic abundance and direct-detection prospects against LZ 2025 and projected XLZD sensitivity.
- **In plain words**: In the early universe, after inflation ended, energy had to be handed from a hidden population of particles to the ordinary matter we know, and this paper models that hand-off in detail. It asks how a heavy dark matter particle, linked to ordinary matter through the Higgs particle, would have been produced during that period. The authors report that a 5 TeV version can match the observed dark matter amount in two ways, one with weak coupling and one with strong coupling, and that only the strong-coupling version is plausibly within reach of future detectors.
- **Why it matters**: It ties the unknown details of how the universe reheated after inflation to a concrete, testable prediction for direct dark matter detection experiments. The conclusions depend on a simplified, phenomenological treatment of energetic particles, so the strength of the detection predictions should be read with that caveat in mind.
- **Background needed**: - Reheating: the period after inflation when the universe was filled with hot ordinary matter; here it is driven by a scalar population decaying through right-handed neutrinos.
- Seesaw mechanism: a way of explaining tiny neutrino masses by introducing very heavy right-handed neutrinos.
- Higgs portal: a hypothetical link where dark matter interacts with ordinary matter only through the Higgs particle.
- Relic abundance: the amount of dark matter left over today, which must match observations.
- Freeze-in vs freeze-out: two production modes; freeze-in comes from very weak couplings building up slowly, freeze-out from stronger couplings that later shut off as the universe expands.
- Pauli blocking: quantum rule that forbids particles from entering already-occupied states, which slows some production processes.
- Spin-independent cross-section: a measure of how likely a dark matter particle is to scatter off a nucleus in a detector; LZ and XLZD are underground detectors setting limits on it. · level: research-level

<details><summary>Original abstract</summary>

We investigate heavy real-scalar Higgs-portal dark matter production during Pauli-blocked seesaw reheating, in which a scalar population transfers energy to the Standard Model through right-handed neutrinos (RHNs). Using a reheating background obtained from momentum-dependent kinetic equations including Pauli blocking, we consider thermal Higgs scatterings, collisions between energetic Higgs particles from RHN decays and thermal Higgs particles (primary hard-thermal production), and dark matter pair annihilations. The energetic Higgs population is modeled by a phenomenological continuous-energy-loss prescription. For $m_s=5\,\mathrm{TeV}$ and $T_{\max}\simeq526\,\mathrm{GeV}$, the observed relic abundance admits low- and high-coupling solutions, corresponding to freeze-in and freeze-out during reheating within our reduced kinetic description. Primary hard-thermal production shifts the required couplings and extends the viable mass range, with solutions up to $m_s=10\,\mathrm{TeV}$ for $\kappa=10^{-3}$, the largest mass investigated. The high-coupling branch is potentially testable: LZ 2025 already excludes part of the lower-mass region, while the $5\,\mathrm{TeV}$ benchmark predicts $\sigma_{\rm SI}\simeq2.59\times10^{-47}\,\mathrm{cm}^2$, below the LZ 2025 limit but within the projected XLZD sensitivity for 1000 tonne-years. The low-coupling branch remains beyond XLZD reach throughout the investigated mass range.

</details>

### [It's only a paper MOND: Flat megaparsec-scale rotation curves as an artifact of photometric isolation](https://arxiv.org/abs/2612.18036)
*Qinxun Li, Kyle Dawson, Martin Kilbinger et al.* · `astro-ph.CO` · arXiv:2612.18036v1 · relevance 0.12

- **In one sentence**: Using spectroscopically confirmed isolated galaxies, this paper argues that weak-lensing evidence for flat Mpc-scale rotation curves predicted by MOND is an artifact of misclassifying galaxies as isolated when photometric redshifts are used.
- **In plain words**: Galaxies spin, and the speed of their outer stars and gas is usually used to infer how much unseen mass surrounds them. A recent study claimed that the outer rotation stays flat out to distances of millions of light-years, which an alternative theory called MOND predicts and which would challenge dark matter. This paper re-examines that claim using galaxies whose distances are measured precisely, and finds that their rotation curves actually decline, with flat curves appearing mainly when galaxies are wrongly picked as isolated.
- **Why it matters**: It bears directly on a dispute between dark matter and modified-gravity explanations of galactic dynamics, and it suggests a specific methodological error (using approximate photometric redshifts to select isolated galaxies) that could affect other lensing studies. The text does not show whether other teams accept this diagnosis, and the significance levels quoted rest on the paper's own sample and analysis.
- **Background needed**: - Rotation curve: how orbital speed of stars or gas changes with distance from a galaxy's center; a flat curve at large radius usually implies more mass than visible matter.
- Dark matter: hypothetical unseen matter invoked to explain such flat curves.
- MOND (Modified Newtonian Dynamics): an alternative that changes gravity at very low accelerations instead of adding unseen mass.
- Weak lensing: measuring tiny distortions of background galaxy shapes caused by foreground mass, used here to probe halos out to megaparsec (million parsec) scales.
- Spectroscopic vs photometric redshift: spectroscopic redshift is a precise distance from a galaxy's light spectrum; photometric redshift is a rougher estimate from brightness in a few color filters, so misjudging which galaxies are truly isolated is easier.
- NFW halo: a standard model of how dark matter is distributed, whose rotation curves decline at large radius.
- Sigma (σ): a measure of statistical significance; higher means less likely to be chance. · level: research-level

<details><summary>Original abstract</summary>

Flat rotation curves of galaxies at kpc scale have been interpreted as evidence for dark matter. An alternative phenomenology, Modified Newtonian Dynamics (MOND), predicts that the flatness extends to the Mpc scale, whose observational detection is claimed by a recent weak-lensing measurement, as a challenge to dark matter. Selecting isolated galaxies with spectroscopic redshifts, we find clear evidence that their rotation curves decline at $2.6\sigma$. The declining rotation curves are consistent with Navarro--Frenk--White halos and reject the flat model predicted by MOND at $6$--$7\sigma$. In dense environments, the two-halo contribution or the satellite contamination is responsible for flat or rising curves at large radii. The root reason for the MOND-like flat rotation curves is a failure to select isolated galaxies from photometric redshifts. We demonstrate this by injecting redshift errors into the spectroscopic sample.

</details>

## Galaxies

### [SCARF: Simulating clustered star formation in the early galaxies](https://arxiv.org/abs/2612.18904)
*Yingtian Chen, Oleg Y. Gnedin, Hui Li et al.* · `astro-ph.GA` · arXiv:2612.18904v1 · relevance 0.18

- **In one sentence**: SCARF is a suite of ten cosmological zoom-in hydrodynamical simulations with a sub-grid star cluster formation model, examining how clustered star formation in z≳5 galaxies arises and how bursty it is on 10-Myr timescales.
- **In plain words**: Telescopes like JWST see very early galaxies whose star formation is concentrated in compact, cluster-like knots. This paper uses computer simulations of ten galaxies grown from the early universe to study how such star clusters form and how they affect their host galaxies. The authors report that star formation looks bursty over short times, that the clusters' mass distribution resembles young clusters nearby, and that cluster formation efficiency rises with star formation intensity and levels off near 50%.
- **Why it matters**: If correct, it suggests that cluster-dominated star formation seen by JWST may follow from ordinary gas-rich conditions in early galaxies rather than requiring an unusual mode of star formation. The text alone does not show how robust the sub-grid cluster model is, so this conclusion depends on that model's assumptions.
- **Background needed**: - Redshift z: a measure of distance and lookback time; z≳5 means the universe was under about a billion years old.
- Gravitational lensing: a foreground mass magnifies distant galaxies, letting telescopes resolve small structures.
- Star formation rate (SFR): how many solar masses of stars form per year.
- Star-forming main sequence: the tight correlation between a galaxy's stellar mass and its SFR.
- Zoom-in simulation: a high-resolution re-simulation of one region of a larger cosmological volume.
- Sub-grid model: a simplified recipe for processes too small for the simulation grid to resolve, such as individual cluster formation.
- Initial cluster mass function: how many clusters form at each mass when they are born; its slope describes how steeply numbers fall with mass.
- Cluster formation efficiency: the fraction of newly formed stars that end up in bound star clusters.
- Feedback: energy and momentum from young stars that heat and push gas in the host galaxy.
- Dex: a logarithmic unit; 0.2 dex is about a 58% scatter and 1 dex is a factor of 10. · level: research-level

<details><summary>Original abstract</summary>

James Webb Space Telescope (JWST) observations of lensed galaxies at $z\gtrsim5$ have revealed compact, star cluster-like systems that host majority of the total star formation. Understanding their origin requires simulations that connect cluster growth to the quickly evolving galactic environment. In this work, we present the Simulating Clustered stAR Formation (SCARF) project, a suite of cosmological zoom-in hydrodynamical simulations with a detailed sub-grid model for star cluster formation. The ten simulated galaxies reach stellar masses of $10^{9-10}\,M_\odot$ by $z=5$, typical of JWST galaxies at this epoch, covering morphologies from thin disks to giant clumps. Their star formation rates (SFRs) measured on a timescale of 100-Myr reproduce the nearly linear star-forming main sequence. However, the SFR measured over 10-Myr is highly bursty: the scatter rises from about 0.2 dex at $M_\star=10^{10}\,M_\odot$ to about 1 dex at $M_\star=10^8\,M_\odot$. This burstiness reflects the rapid formation of massive clusters (age spread $\lesssim1$ Myr) and their strong feedback on the host galaxy interstellar medium. The resulting initial cluster mass function has a slope of $-2.13\pm0.07$, similar to young clusters in the local Universe and the high-$z$ massive clusters. We find that the cluster formation efficiency rises with the SFR surface density and saturates at around $50\%$, matching observations of both nearby and high-$z$ galaxies. These results suggest that the cluster-dominated star formation seen by JWST is a natural outcome of gas-rich environments in the early galaxies, not an exotic mode.

</details>

### [The Milky Way Rotation Curve from Non-Dirichlet General Relativity](https://arxiv.org/abs/2612.13955)
*K. Sravan Kumar, Wolfgang J. R. Enzi, David J. Bacon* · `astro-ph.GA` · arXiv:2612.13955v1 · relevance 0.15

- **In one sentence**: The paper applies a non-Dirichlet formulation of general relativity, with a coarse-grained area-to-volume effective source, to the Milky Way's circular-velocity curve, comparing it via Bayesian evidence against Dirichlet GR with an Einasto dark matter halo using 54 Gaia/APOGEE and inner-Galaxy HI/CO measurements.
- **In plain words**: The paper asks whether the way the Milky Way's stars and gas orbit its center can be explained by gravity alone, without invoking an unseen dark matter halo. The authors modify how the gravity equations are set up at the boundary of a finite region, then test the prediction against 54 measured orbital speeds. They report that this approach fits about as well as the standard model with dark matter when no extra prior is used, and fits better when a stellar-to-halo mass relation is imposed.
- **Why it matters**: Explaining galactic rotation without dark matter is a long-running question in astronomy, so a result that matches the data this well is worth checking. However, the claimed explanation rests on a modified formulation of general relativity and on a Bayesian preference that depends on the chosen priors, so it should be treated as a proposal for independent testing rather than a settled result. A companion paper testing 143 galaxies is mentioned but its results are not described here.
- **Background needed**: - General relativity: Einstein's theory of gravity; the "Einstein-Hilbert action" is its standard mathematical starting point.
- Dirichlet vs non-Dirichlet: a choice of boundary conditions on the edge of a region; the paper's variant keeps an extra boundary term.
- Rotation curve: how fast stars and gas orbit at each distance from the galactic center; the Keplerian falloff is the speed expected from visible mass alone.
- Dark matter halo (Einasto profile): an invisible mass distribution in standard models used to explain flat or high orbital speeds.
- Stellar-to-halo mass relation (SHMR): an empirical link between a galaxy's starlight and its halo mass, used here as a prior.
- Bayesian evidence and Bayes factor: a score for how well a model explains data, accounting for complexity; a log Bayes factor of about 8 is a strong preference in common scales.
- Gaussian-process covariance: a way of modelling correlated errors between nearby radii.
- Gaia, APOGEE, HI/CO: stellar survey and gas-tracing observations used as data. · level: research-level

<details><summary>Original abstract</summary>

We investigate the Milky Way galactic rotation curve within a non-Dirichlet formulation of general relativity (ND-GR) based on the Einstein-Hilbert (EH) action for finite timelike hypersurfaces. We retain the canonical momentum associated with the induced hypersurface geometry and use statistical area-to-volume coarse-graining to construct an effective gravitational source. We solve the resulting stationary spherical weak-field equation for the observed baryonic distribution. We confront the predicted circular velocities with 54 measurements from Gaia/APOGEE stellar kinematics and inner-Galaxy HI/CO observations of the Milky Way (MW) galaxy, accounting for radial correlations through a Gaussian-process covariance. We compare the ND-GR prediction with those from standard (Dirichlet) GR assuming an Einasto dark matter halo with and without stellar-to-halo mass relation (SHMR) priors. We found that ND-GR and the Einasto profile free from SHMR constraints have nearly equal Bayesian evidence. When we impose the SHMR prior, ND-GR is preferred by a logarithmic Bayes factor of approximately $8.2$. Furthermore, finite-radius matching of the ND-GR solution gives a Keplerian exterior consistent with recent Gaia-based reconstructions of the MW rotation curve. The inferred matching radius and effective Galactic mass are $17.42^{+0.37}_{-0.32}\,{\rm kpc}$ and $1.957^{+0.039}_{-0.025}\times10^{11}M_\odot$, respectively. Thus, our analysis provides a geometrical explanation of the MW galactic rotational curve from non-Dirichlet GR without dark matter or modification of the EH action. In a companion paper, we further test the formalism with the 143 galaxies from the Spitzer Photometry and Accurate Rotation Curves (SPARC) data.

</details>

## Exoplanets and planetary science

### [A Prograde and Aligned Orbit for the Disintegrating sub-Martian Exoplanet BD+05 4868 Ab](https://arxiv.org/abs/2612.17747)
*Steven Giacalone, Andrew W. Howard, Morgan Saidel et al.* · `astro-ph.EP` · arXiv:2612.17747v1 · relevance 0.10

- **In one sentence**: Using Keck Planet Finder radial velocities and CHEOPS photometry of three transits, the authors measure a projected spin-orbit tilt of 14° (+22/−23) for the disintegrating sub-Martian planet BD+05 4868 Ab, consistent with alignment and excluding polar and retrograde orbits.
- **In plain words**: Some very small rocky planets orbit so close to their stars that they are slowly evaporating, leaving dust tails behind. This paper measures how tilted the planet's orbit is compared with the spin of its star, using a set of observations of the planet passing in front of its star. The result is that the orbit lines up roughly with the star's equator, which is what a calm, non-violent origin would predict.
- **Why it matters**: Only four disintegrating planets are known, and their origins are unclear, so a first orbital-tilt measurement for one of them helps test whether they formed in place or were pushed inward by other planets. The text does not say how strongly this single measurement settles that question; the uncertainty is large (about ±22°).
- **Background needed**: - Exoplanet: a planet orbiting a star other than the Sun.
- Transit: the dip in starlight when a planet passes in front of its star; timing and shape of the dip reveal orbit and size.
- Radial velocity: tiny wobbles in a star's motion, measured from shifts in its light, used to find planet mass.
- Orbital tilt (here, projected obliquity λ): the angle between a planet's orbit and the star's spin axis; aligned means near 0°, polar near 90°, retrograde beyond 90°.
- Disintegrating planet: a rocky world losing mass fast enough that dust clouds from it can block part of the star's light; the text predicts such planets survive only a few million years.
- Keck Planet Finder and CHEOPS: a ground-based spectrograph and a European space telescope used for the observations.
- Sub-Martian: less massive than Mars. · level: research-level

<details><summary>Original abstract</summary>

The smallest detectable exoplanets are disintegrating planets: rocky worlds less massive than Mars orbiting so close to their stars that they shed comet-like tails of dust that obscure large fractions of the stellar surface. However, these worlds are short-lived, with mass-loss rates that are predicted to destroy them within a few million years, making them rare relative to intact planets. Only four disintegrating planets have been discovered thus far and their origin is still largely shrouded in mystery. Do these planets form quiescently like other close-in, rocky exoplanets? Or do they have more dynamically turbulent origin, beginning their lives at greater distances only to be launched inward via interactions with other planets? The tilt angle between the planet orbit and the stellar equator can discriminate between these possibilities, but this angle has never been measured for a disintegrating planet. Here, we report contemporaneous Keck Planet Finder radial velocities and CHEOPS photometry of three transits of the disintegrating planet BD+05 4868 Ab, from which we measure a projected orbital tilt of $\lambda = 14 ^\circ$ $^{+22}_{-23}$. Our measurement is consistent with alignment and excludes polar and retrograde orbits, favoring a relatively quiescent origin. BD+05 4868 Ab is the lowest-mass exoplanet with a measurement of orbital tilt to date.

</details>

### [No recent long-lived habitable states on Venus due to spin-climate interaction](https://arxiv.org/abs/2612.18527)
*Andrea M. Salazar, Robin Wordsworth* · `astro-ph.EP` · arXiv:2612.18527v1 · relevance 0.10

- **In one sentence**: A coupled atmospheric-tide and spin-evolution model argues that a habitable Venus would have been pushed into a fast-spinning, low-cloud state that triggers a runaway greenhouse, limiting any habitable period to early and short-lived episodes.
- **In plain words**: Venus today is a hot, dry planet, but it may once have had liquid water on its surface. This paper asks whether that early wet phase could have changed how fast Venus spins, and whether the spin change then shut the habitable phase down. The authors model how the atmosphere's heat-driven tide and the planet's rotation affect each other over billions of years.
- **Why it matters**: It links Venus's climate history to its unusually slow rotation, a link earlier habitability studies did not include, and it has implications for how Venus-like exoplanets might look. The text gives only the model's conclusions, so how robust they are depends on assumptions not described in this summary.
- **Background needed**: - Habitable here means the surface could hold liquid water, which depends on cloud cover and greenhouse heating.
- Atmospheric thermal tide: a pressure wave in the atmosphere, driven by daytime solar heating, that can exert torque on a planet and change its spin.
- Runaway greenhouse: a feedback where warming adds water vapour, which traps more heat, until the oceans boil away.
- Rotation period: the length of a planet's day; Venus's day is currently about 243 Earth days.
- Giant impact: a large collision during planet formation that could have altered a planet's spin.
- The Sun was dimmer early on and brightens over time, which the paper uses to set how long habitability can last. · level: research-level

<details><summary>Original abstract</summary>

Venus could have been habitable with surface liquid water for up to four billion years if it always had a slow rotation that promoted strong cloud cover. However, atmospheric evolution can affect spin through the atmospheric thermal tide, and past habitable periods could therefore drive Venus into a spin state different from that observed today. This coupling between climate and rotation rate has not been considered in previous studies of Venus's habitability history. Here we show using a coupled atmospheric tide and spin evolution model that the strong atmospheric thermal tide generated by a habitable atmosphere pushes the planet into a rapidly rotating regime with weak cloud cover, inducing a runaway greenhouse. In the model, the duration of the habitable state decreases the later it begins, as a brighter Sun requires progressively slower rotation to maintain habitability. The maximum duration is 300 million years if Venus's initial rotation rate was slow and habitability started soon after formation. Only planets with initial rotation periods longer than 4 days reached a modern Venus spin state within the age of the Solar System, suggesting a giant impact slowed Venus's rotation during formation. Our results suggest that if Venus had a habitable state, it was early in its history and short-lived. They also imply that Venus-like exoplanets around Sun-like stars are unlikely to be observed in a habitable state.

</details>

## High-energy astrophysics

### [Two distinct mechanisms for radio pulsar emission: observational evidence from Murriyang and MeerKAT](https://arxiv.org/abs/2612.17835)
*Ma\l{}gorzata Cury\l{}o, Simon Johnston, Ashley Bransgrove et al.* · `astro-ph.HE` · arXiv:2612.17835v1 · relevance 0.14

- **In one sentence**: Using polarisation and spectral data from 53 millisecond pulsars, the authors separate radio profile components from the polar cap and from beyond the light cylinder, and report that their spectral and polarisation properties differ, which they argue points to two emission mechanisms.
- **In plain words**: Pulsars are spinning neutron stars that sweep out radio beams, and it is still unclear where in their magnetic environment the radio light is made. This study looked at 53 fast-spinning pulsars observed at several radio frequencies and polarisation angles, and split their pulses into two kinds of parts. The authors found that one kind behaves like the typical pulsar population, while the other shows much wider variation that tracks the magnetic field strength at the edge of the light cylinder.
- **Why it matters**: If the two groups of radio emission really come from different places and mechanisms, that would help settle a long-running question about how pulsars make radio waves. The text does not show how far the interpretation holds beyond the sample, so it should be read as a proposed explanation tested against observations, not a settled result.
- **Background needed**: - Pulsar: a rapidly spinning neutron star that emits beams of radio waves, like a lighthouse.
- Polar cap: the region around the magnetic poles on the star's surface, where field lines are open.
- Light cylinder: the imaginary boundary where an object corotating with the star would reach the speed of light; beyond it, field lines cannot stay co-rotating.
- Current sheet: a thin layer of charged particles beyond the light cylinder, thought to produce gamma rays.
- Spectral index: how a source's brightness changes with radio frequency.
- Linear polarisation fraction: the share of the radio wave's oscillation that is aligned in one direction.
- Millisecond pulsar: an old, very fast-spinning pulsar.
- Magnetospheres simulations: computer models of the charged-particle environment around a pulsar, used to test emission ideas. · level: research-level

<details><summary>Original abstract</summary>

After decades of studies, the mechanisms responsible for coherent radio emission from pulsars remain poorly understood. Recent observations and theoretical considerations suggest that there are at least two distinct regions producing radio waves: above the polar cap and beyond the light cylinder near the current sheet where gamma rays are produced. Here, we analyse phase- and frequency-resolved polarimetric and spectral data from a sample of 53 millisecond pulsars to identify separate profile components originating from the polar cap and from beyond the light cylinder. We show that spectral indices and linear polarisation fractions of the polar cap components resemble those of the general pulsar population, whereas for the light cylinder components both properties are characterised by much wider, possibly bimodal distributions. In particular, we find strong correlation of luminosity and spectral index of the light cylinder components with the magnetic field strength at the light cylinder, which is not observed for the polar cap components. We argue that these differences are indicative of two distinct emission mechanisms and discuss them in the context of numerical simulations of pulsar magnetospheres.

</details>

### [Equal- and unequal-mass subpopulations of binary black holes with distinct spins](https://arxiv.org/abs/2612.18144)
*Jack Heinzel, Matthew Mould* · `astro-ph.HE` · arXiv:2612.18144v1 · relevance 0.12

- **In one sentence**: The paper introduces an improved nonparametric PixelPop model and applies it to GWTC-5 gravitational-wave data to map the joint population of binary black hole masses, mass ratios, and effective aligned and precessing spins.
- **In plain words**: Pairs of black holes that spiral together and merge send out ripples in space-time called gravitational waves. This paper uses a catalogue of such detected mergers to build a detailed statistical map of what kinds of black-hole pairs exist, looking at their masses and how their spins are oriented. The authors report several sub-populations: near-equal-mass pairs cluster around roughly 10 and 32 solar masses, and pairs with unequal masses show features near 21 and 59 solar masses.
- **Why it matters**: Mass and spin patterns in merging black holes are clues to how those pairs formed, so a finer population map can test formation scenarios. The paper suggests that some of the unequal-mass features may be consistent with black holes made by earlier mergers, but it describes this interpretation as only partly consistent, so the link is not settled.
- **Background needed**: - Binary black hole: two black holes orbiting each other, which can merge and emit gravitational waves.
- Gravitational-wave catalogue (GWTC): a public list of detected mergers; GWTC-5 is the fifth release named in the text.
- Population model: a statistical description of how often different kinds of sources occur, inferred from many detections rather than from one event.
- Nonparametric model: one that builds the shape of the distribution from the data with a flexible grid of pixels, instead of assuming a fixed formula.
- Mass ratio q: the smaller mass divided by the larger one; q near 1 means near-equal masses.
- Spin: how fast a black hole rotates. Aligned spins point along the orbit; precessing spins tilt and wobble it. Effective spin is a combined summary of the aligned component.
- Solar mass: the mass of the Sun, the unit used for black-hole masses.
- Hierarchical mergers: when a black hole formed by one merger merges again, which can give heavier black holes and different spins. · level: research-level

<details><summary>Original abstract</summary>

The astrophysical processes leading to binary black-hole mergers imprint features in the underlying joint distribution of source properties that are measurable with gravitational waves, such as masses and spins. Uncovering these features requires flexible multidimensional population models. To this end, we introduce an improved version of the nonparametric model PixelPop and use GWTC-5 to infer the four-dimensional population of masses, mass ratios, and effective aligned and precessing spins in high resolution. Near equal masses, the mass spectrum peaks at $\sim 10\,M_\odot$ and $\sim 32\,M_\odot$, with narrow effective-spin distributions and preferential spin alignment at $\sim 10\,M_\odot$ but consistency with isotropic spins at $\sim 32\,M_\odot$. For mass ratios $q \sim 0.5$, we observe primary-mass features at $\sim 21\,M_\odot$ and $\sim 59\,M_\odot$ with wider spin distributions, broadly consistent with the products of repeated black-hole mergers. However, the $\sim 21\,M_\odot$ sources are in slight tension with this interpretation, as their primary black holes are typically heavier and their precessing spins typically smaller than expected from the merger remnants of $\sim 10\,M_\odot$ sources.

</details>

## Stars and the Sun

### [Intrinsic multiplicity of OB stars from Gaia DR4 epoch astrometry: binary fraction and period distributions across mass and age](https://arxiv.org/abs/2612.19019)
*Jasmine Vrancken, Hugues Sana* · `astro-ph.SR` · arXiv:2612.19019v1 · relevance 0.11

- **In one sentence**: Uses Gaia DR4 epoch astrometry and an SDSS-V catalogue of OB stars, with simulated binaries for selection corrections, to measure the binary fraction and orbital period distribution of massive stars as a function of mass and age.
- **In plain words**: Many massive stars come in pairs that orbit each other, and knowing how common these pairs are, and how far apart they sit, helps test models of how such stars evolve. This paper uses a large set of precise star-position measurements from the Gaia satellite, combined with mass and age estimates, to find how many massive stars are in pairs with orbits of about 100 to 2,000 days. The authors report a binary fraction of about 22 to 25 percent for stars of roughly 2.8 to 47 times the Sun's mass, based on around 5,500 characterised binaries.
- **Why it matters**: Pairs with orbits longer than about 100 days have been hard to study because samples were small, so this larger sample fills that gap. The finding that the period distribution needs an exponential cutoff, and the weak hint of age dependence, could feed into binary evolution and population synthesis models, though the text does not show how strongly these will change those models.
- **Background needed**: - OB stars: very hot, very massive young stars, typically several times the Sun's mass or more.
- Binary fraction: the share of stars that have a companion star.
- Orbital period: the time one star takes to orbit the other; here, roughly 100 to 2,000 days.
- Astrometry: precise measurement of star positions over time; a star wobbling because of an unseen companion reveals the orbit.
- Epoch astrometry (Gaia DR4): position measurements at many individual times, which allow orbit fitting.
- Selection function: a correction for which binaries a survey can actually detect, built here from 10^6 simulated binaries.
- Power law and exponential cutoff: mathematical shapes describing how likely each orbital period is.
- Kuiper test: a statistical test for whether two samples come from the same distribution. · level: research-level

<details><summary>Original abstract</summary>

Binary statistics of massive stars are crucial input for binary evolution theories and population synthesis models. Nevertheless, massive binaries has so far been constrained by small samples, in particular for periods longer than ~100 d. Gaia DR4 epoch astrometry now enables the analysis of a large, homogenous sample in this period range. We aim to constrain the binary fraction and orbital period distribution of OB stars as a function of primary mass and age, using a large homogenous sample characterized by SDSS-V and Gaia DR4. We fit astrometric orbital solutions to the Gaia DR4 epoch astrometry and combine them with masses and ages from an SDSS-V catalogue of OB stars. We derive our four-dimensional selection function by deploying our binary detection and orbital fitting approach on 10^6 simulated binaries covering the parameter space that we investigate. This allows us to constrain the intrinsic binary fraction and orbital parameter distribution as a function of the stellar masses, orbital periods and sample distances. We search for mass and age dependence of the period distributions with a Kuiper test. Within 100 and ~2 000 d, we obtain bias corrected binary fractions of 21.9--25.4% for primary masses between 2.8 and 47 Msun. Our sample contains ~5 500 characterized binaries, substantially extending the number of massive binaries at long periods and complementing spectroscopic samples at shorter periods. When combined with the short period constraints of previous studies, the period distribution is not well described by a single power law over $\log P \in [0.15, 3.5]$; an additional exponential cutoff is required. We find a hint of age dependence in the period distribution and binary fraction of our highest mass bin (15--47 Msun), however, no statistically significant dependence on age, neither at 2--6~Myr for the high mass stars nor up to ~400 Myr for the intermediate mass stars.

</details>

### [The synchronized solar dynamo](https://arxiv.org/abs/2612.18436)
*F. Stefani, G. M. Horstmann, G. Mamatsashvili et al.* · `astro-ph.SR` · arXiv:2612.18436v1 · relevance 0.10

- **In one sentence**: The paper proposes a solar dynamo model in which tidal forcing from the planets triggers three magneto-Rossby waves in the solar tachocline, with beat periods claimed to match the quasi-biennial, Schwabe, Hale-linked and Suess-de Vries cycles.
- **In plain words**: The Sun's magnetic activity rises and falls on several overlapping timescales, from about two years up to roughly two centuries. This paper proposes that a set of slow waves in a thin layer inside the Sun, pushed by the gravitational pull of the planets, could produce these rhythms together. The authors report that a refined version of the model correlates strongly (up to 0.88) with extreme solar events, and suggest it might also explain why the Sun is quieter than similar stars.
- **Why it matters**: Explaining many solar cycles with one mechanism would be significant if it holds, and the link to planetary motion is a distinctive claim. However, the text is a short abstract only, so the physics, the statistical tests and the handling of alternative explanations cannot be checked from it; the claims should be treated as unverified.
- **Background needed**: - Solar dynamo: the process, thought to occur in the Sun's interior, that generates its magnetic field and drives the roughly 11-year sunspot cycle.
- Tachocline: a thin transition layer inside the Sun where the rotation pattern changes sharply; the magnetic field is thought to be amplified there.
- Magneto-Rossby waves: slow waves in a rotating, magnetized fluid, influenced by the rotation and the magnetic field.
- Tidal triggering: the idea that the gravitational pull of the planets periodically pushes on the Sun's internal motions.
- Beat period: the slow cycle produced when two close frequencies interfere, like the wobble heard when two nearby tuning forks sound together.
- Schwabe cycle (about 11 years), Hale cycle (about 22 years, the full magnetic polarity reversal), and Suess-de Vries cycle (about 193 years) are established terms for solar activity rhythms.
- Quasi-biennial oscillation: an irregular roughly two-year rhythm in solar activity.
- Correlation of 0.88: a strong statistical association, but the text does not say how it was measured or tested. · level: research-level

<details><summary>Original abstract</summary>

We present a model of the solar dynamo which appears capable of consistently explaining its various periodicities across a wide range of timescales. This model is based on the tidal triggering of three magneto-Rossby waves in the solar tachocline with periods ranging from 100 to 300 days. The first beat period of these three waves corresponds to the quasi-biennial oscillation (QBO) of 1.723 years, while the second beat period of 11.07 years corresponds to the Schwabe cycle. A further beat between the 22.14-year Hale cycle and a 19.86-year period, related to the rosette-like motion of the Sun around the barycenter of the planetary system, leads to a Suess-de Vries cycle of 193 years. A refined version of the model shows a strong correlation of up to 0.88 with extreme solar events. The model may also explain why the Sun is much quieter than other stars of a similar type.

</details>

## Chemical physics

### [Machine-learned molecular dynamics on a photonic processor](https://arxiv.org/abs/2612.18783)
*Pascal Friederich* · `physics.comp-ph` · arXiv:2612.18783v1 · relevance 0.19

- **In one sentence**: The paper runs molecular dynamics with neural-network interatomic potentials evaluated on a commercial photonic (optical) processor, tests whether its analog errors are tolerable over long simulations, and estimates the speed-up that future photonic hardware could give.
- **In plain words**: Computer simulations of how atoms move use machine-learned models that must run a large neural network at every tiny time step, which is slow. This work tries running those networks on a photonic chip, which does the core matrix arithmetic with light and is fast and energy-efficient but less precise than a normal processor. The authors ran three test cases (proton transfer in a water cluster, lithium movement in a solid electrolyte, and a ring-closing reaction) and report that the results mostly matched those from a regular CPU within statistical noise.
- **Why it matters**: It addresses whether an emerging, low-energy hardware type can be trusted in simulations where each output feeds the next input, so errors could accumulate. The projected speed-ups are estimates that depend on future hardware that evaluates the whole network, so they should be read as projections rather than demonstrated gains.
- **Background needed**: - Molecular dynamics: simulating how atoms move over many small time steps (femtoseconds) by computing forces.
- Machine-learned interatomic potential: a neural network trained to mimic quantum-mechanical energies and forces, much cheaper than direct quantum calculations.
- Photonic processor: a chip that performs matrix multiplications using light; fast and energy-efficient but analog, so results carry small errors.
- Analog error: small inaccuracies from physical hardware rather than exact digital arithmetic.
- Chain rule: the calculus step used to get forces from energies; errors in its intermediate products can be amplified.
- Committee of networks: several networks run together to estimate uncertainty, multiplying the compute cost.
- Free energy and statistical noise: thermodynamic summaries and the random fluctuation expected in simulation averages. · level: research-level

<details><summary>Original abstract</summary>

Machine-learned interatomic potentials give near-quantum accuracy in molecular dynamics, but every femtosecond time step requires a full network evaluation, which limits the accessible timescales. Photonic processors promise fast and energy-efficient matrix products, yet it is unknown whether simulations, in which every output becomes the next input, tolerate their analog errors, and what speed-up can potentially be expected. Here we run molecular dynamics with neural-network potentials evaluated on one of the first commercially available photonic processors, for proton transfer in a water cluster, lithium diffusion in a solid electrolyte and a ring-closing reaction. Networks distilled from foundation models into the operations of the photonic processor reproduce the structure, dynamics and free energies of the same networks on a CPU, mostly within statistical noise. We show that the precision of current photonic hardware meets the error tolerance of molecular dynamics, for a global descriptor once the few products amplified by the chain rule stay on the CPU. The time per call of the photonic processor already meets the requirement for a speed-up, and we determine the throughput at which future photonic processors that evaluate the whole network would accelerate atomistic simulations, several-fold for single networks and by more than an order of magnitude for committees of networks.

</details>

### [The Signatures of Nuclear Motion in Electronic Excited State Dynamics of Water Complexes](https://arxiv.org/abs/2612.18610)
*Hannah Bertschi, George Trenins, Connor L. Box et al.* · `physics.chem-ph` · arXiv:2612.18610v1 · relevance 0.10

- **In one sentence**: Simulations of light-triggered charge transfer in a phenanthrene/water dimer show that nuclear (atomic) motion, including quantum and anharmonic effects, can reverse the charge transfer, with hydrogen motion in one water molecule playing a decisive role.
- **In plain words**: The paper studies what happens when light hits a small complex of a carbon-ring molecule (phenanthrene) sitting next to a water molecule, causing electric charge to shift between them. The authors model how the atoms move, including quantum effects, and find that this motion can flip the direction of the charge transfer. Hydrogen movement in one water molecule appears to be a key factor.
- **Why it matters**: Charge transfer at water-carbon interfaces matters for photochemistry and energy conversion, so understanding which atomic motions drive it is useful. The text is a computational study of one small model system, so its results may not transfer directly to bulk or real interfaces; the text does not say how far they generalise.
- **Background needed**: - Charge transfer: after light absorption, electrons move from one molecule to a neighbouring one.
- Time-dependent density functional theory (RT-TDDFT): a quantum-chemistry method that simulates how electrons respond to light over time.
- Ehrenfest / multitrajectory dynamics: a way of coupling moving atoms with electron behaviour by averaging over many simulated atomic trajectories.
- Nuclear motion: the vibrations and movements of atomic nuclei, which can be large-amplitude here.
- Anharmonic and quantum nuclear effects: departures from simple spring-like vibrations and from classical atomic behaviour, which the authors find matter for spectra.
- Path-integral methods: a standard quantum-statistical benchmark used to check the sampling of atomic positions.
- Nonadiabatic coupling: interaction that lets the system move between electronic energy states, not just stay on one. · level: research-level

<details><summary>Original abstract</summary>

We investigate light-induced charge transfer in a phenanthrene/water dimer complex using real-time time-dependent density functional theory (RT-TDDFT) coupled to multitrajectory Ehrenfest (MTEF) dynamics. The complex exhibits substantial large-amplitude nuclear motion that needs to be captured in the sampling of nuclear positions and momenta. We first benchmark sampling approaches for the isolated water dimer against path-integral methods, demonstrating that both anharmonic and quantum nuclear effects are essential for an accurate description of vibronic spectra. We find that quantum thermostat (QT) molecular dynamics offers an accurate and efficient description of these effects, whereas harmonic sampling leads to spurious low-energy spectral features. Our simulations on the phenanthrene/water dimer complex show that nuclear motion enables a reversal of the charge transfer after photoexcitation. By analysing the molecular-orbital populations and localization, as well as nonadiabatic coupling along selected trajectories, we establish that the hydrogen motion in one water molecule can have a decisive contribution to the charge-transfer reversal. We further establish that both adiabatic and nonadiabatic channels contribute to this process. Our results offer a deeper understanding of the nuclear motion mechanisms impacting charge transfer at water-carbon interfaces.

</details>

## Materials science

### [Geometry-Agnostic Atom Segmentation with Blob-Net](https://arxiv.org/abs/2612.17515)
*Austin C. Houston, Darel Pates, Elizabeth Heon et al.* · `cs.LG` · arXiv:2612.17515v1 · relevance 0.12

- **In one sentence**: Blob-Net is a deep learning model trained on simulated images of randomly placed atoms, rather than ordered lattices, to locate atomic columns in transmission electron microscopy images of materials with unknown or defective structures.
- **In plain words**: Scientists use powerful microscopes to take pictures of individual atoms in materials, and computer programs help locate each atom in those pictures. Existing programs work well when atoms sit in a neat repeating pattern but struggle with unfamiliar or disordered arrangements. This paper describes a program trained on computer-generated images of atoms scattered at random, which the authors report works about as well on neat patterns and better on irregular regions such as boundaries, edges and defects.
- **Why it matters**: Defects and boundaries often control how materials behave, so tools that handle them reliably could help researchers study unknown structures. The text reports only comparisons with periodic lattices and defect structures; it does not give the size of the improvement or show results on real-world materials beyond what is described, so the practical impact is still uncertain.
- **Background needed**: - Transmission electron microscopy (TEM): an electron beam passes through a thin sample to form images that can resolve individual atomic columns.
- Atomic segmentation: automatically finding and marking where each atom column is in an image.
- Periodic lattice: a regular, repeating arrangement of atoms, like tiles on a floor.
- Defects and boundaries: places where the regular pattern breaks, such as missing atoms, grain boundaries or edges of a crystal.
- Deep learning model: a neural network learned from many example images rather than programmed by hand.
- Simulated training data: artificial images generated by computer, used because labeled real images are scarce.
- Geometry prior: an built-in assumption about how atoms are arranged, which this approach deliberately avoids. · level: intermediate

<details><summary>Original abstract</summary>

Segmentation of atomic resolution images in transmission electron microscopy is a critical step for quantifying crystal structure and defects in materials. Deep learning models are regularly used to localize atomic columns in periodic lattices and known defect structures, but struggle to generalize to unknown structures. Here, we introduce Blob-Net, a deep learning model trained on simulated images of randomly placed atoms instead of atoms in a lattice. This training eliminates encoding crystal geometry priors into the network, resulting in a network that remains competitive on periodic lattices and improves model predictions on nonperiodic lattices and defect structures such as boundaries and edges. This new approach in atomic segmentation enables more robust analysis of unidentified atomic structures where interesting scientific phenomena may be present, and which are difficult to analyze reliably by other methods.

</details>

### [Field-dependent magnetic states in dipole-coupled halves within Fe$_3$O$_4$@SiO$_2$ nanoellipsoids](https://arxiv.org/abs/2612.18446)
*Tatiana Smoliarova, Patrick Steinkraus, Andr\'as Kov\'acs et al.* · `cond-mat.mtrl-sci` · arXiv:2612.18446v1 · relevance 0.10

- **In one sentence**: Electron tomography of a single Fe3O4@SiO2 nanoellipsoid, used to build a 3D digital twin for micromagnetic simulations, shows that a narrow gap splitting the magnetic core into two dipole-coupled halves controls the field range over which their magnetizations point antiparallel, with off-axis electron holography used to confirm parallel and antiparallel states.
- **In plain words**: Tiny magnetic particles coated with silica were studied to understand how their magnetism flips direction when an external magnetic field is swept back and forth. The core of each particle is effectively two magnetic halves separated by a thin gap, and the researchers rebuilt the exact three-dimensional shape of one particle from electron microscope images. Simulations using that realistic shape predicted a much narrower range of fields where the two halves point in opposite directions than a simpler hand-made model, and electron holography measurements on a real particle matched the predicted parallel and antiparallel states.
- **Why it matters**: It shows that small shape details, such as curvature and protrusions, can change how a magnetic particle reverses, so simpler two-dimensional models may give misleading hysteresis predictions. This bears on the design of soft magnetic materials, though the text covers a single particle and does not claim broader applications.
- **Background needed**: - Hysteresis loop: a plot of a material's magnetization as an external field is cycled up and down; it shows where and how the magnetization flips.
- Ferrimagnetic: materials whose neighbouring atomic magnetic moments point in opposite directions but do not fully cancel, giving a net magnetization (Fe3O4 is magnetite).
- Dipole-dipole coupling: the magnetic attraction or repulsion between two magnetized regions, like two bar magnets influencing each other.
- Shape anisotropy: the tendency of a magnetization to align along the long axis of a particle because of its shape.
- Micromagnetic simulation: a computer model that calculates magnetization patterns inside a particle of a given shape.
- Electron tomography: reconstructing a 3D shape from many electron microscope images taken at different tilt angles.
- Off-axis electron holography: an electron microscope technique that maps magnetic fields inside nanoscale objects via phase shifts in electron waves. · level: research-level

<details><summary>Original abstract</summary>

Field-dependent magnetic states in Fe$_3$O$_4$@SiO$_2$ nanoellipsoids arise from a two-halves morphology of the Fe$_3$O$_4$ core, which consists of two dipole-dipole-coupled ferrimagnetic halves separated by a narrow gap. Here, electron tomography is used to reconstruct the three-dimensional morphology of an individual Fe$_3$O$_4$@SiO$_2$ nanoellipsoid and to generate a digital twin for micromagnetic simulations of magnetic states along the corresponding hysteresis loop. The tomography-derived model reveals a substantially narrow field interval over which the two halves adopt an antiparallel magnetization configuration compared with a manually constructed model based on two-dimensional TEM projections. The reversal process is governed by the interplay between dipole-dipole coupling and the shape anisotropy of the two ferrimagnetic halves, while surface curvature and geometrical protrusions locally modify the demagnetizing field and influence the magnetization-reversal pathway. Guided by the simulated hysteresis loop, off-axis electron holography measurements were performed on an individual nanoellipsoid and experimentally resolved the parallel and antiparallel magnetic configurations. The results demonstrate that minor geometrical features can substantially alter the magnetization-reversal pathway, emphasizing the importance of realistic three-dimensional particle geometries for accurately describing hysteresis and magnetization reversal in polycrystalline soft magnetic materials.

</details>

## Soft matter and polymers

### [Shock Behavior in 3D Non-Convex Granular Materials](https://arxiv.org/abs/2612.17660)
*Jibril Coulibaly, Joel T. Clemmer, Robert Buarque de Macedo* · `cond-mat.soft` · arXiv:2612.17660v1 · relevance 0.21

- **In one sentence**: A numerical study of how shock waves travel through jammed packings of spherical and non-convex cross-shaped 3D grains, using a bonded-particle simulation method, to assess their shock-absorbing ability.
- **In plain words**: This paper looks at what happens when a sharp pressure wave, like an impact, passes through a pile of small grains. The authors simulated packed grains that are either round or cross-shaped, squeezed at different pressures and hit at different speeds. They report that shocks move more slowly through cross-shaped grains, that faster shocks lose more of their strength, and that the peak pressure passing through cross-shaped grains is lower than through round ones.
- **Why it matters**: The results suggest that grain shape could be a design lever for granular shock absorbers, which matters for protective packaging and impact protection. The text is limited to simulations, so whether these effects hold for real materials is not shown here.
- **Background needed**: - Granular material: a collection of many separate solid particles, like sand, gravel or grain.
- Jammed packing: particles pressed together so tightly that they resist flowing and carry force through contacts.
- Shock wave: a sharp, fast-moving front of compression that travels through a material, often caused by an impact.
- Shock attenuation: the weakening of a shock as it moves through a material.
- Non-convex shape: a shape with inward dents or arms, such as a cross, rather than a smooth convex blob like a sphere.
- Bonded particle method: a simulation technique that links small pieces together to model elastic (springy) deformation of each grain.
- Numerical study: research done by computer simulation rather than physical experiment. · level: research-level

<details><summary>Original abstract</summary>

We numerically investigate shock propagation in granular materials composed of spherical and non-convex cross-shaped grains with the motive of designing granular shock absorbers. We leverage a bonded particle method to simulate elastic deformation and non-spherical 3D grain morphologies. Packings of jammed grains compressed across a range of pressures are impacted at various speeds to study shock propagation. We find that shock speed is highly pressure- and shape-dependent, with shocks traveling slower in cross-shaped grains. Surprisingly, faster shocks experience greater attenuation across grain morphologies given constant shock energy. Further, we find the maximum pressure transmitted through a section of material composed of cross-shaped grains is less than that of spherical grains. Such results suggest engineered non-convex granular materials can provide better shock absorption capabilities over more traditional spherical grains. The methods developed in this report can rapidly test the shock-absorption capability of arbitrary grain shapes.

</details>

### [Polydispersity manifestation on conformational properties of star polymers](https://arxiv.org/abs/2612.18402)
*Ostap Kalyuzhnyi, Khristine Haydukivska* · `cond-mat.soft` · arXiv:2612.18402v1 · relevance 0.11

- **In one sentence**: Simulations and a continuous-chain model show that varying arm lengths (Schulz-Zimm polydispersity) in star polymers increases their relative size and asphericity, with the effect growing with arm number, and that lattice Monte Carlo, coarse-grained molecular dynamics and dissipative particle dynamics agree quantitatively.
- **In plain words**: This paper studies star-shaped molecules: many chains (arms) joined at a central point. In real samples the arms are never exactly the same length, and the authors model that spread using a standard statistical distribution. They compute how the overall size and the shape (how far from a perfect sphere) change, using three different simulation methods and a theoretical model, and find the three simulations agree well with each other.
- **Why it matters**: Real polymer samples always have some spread in chain length, so this checks whether the idealized shape rules for stars still hold when that spread is included. The finding that arm-length spread makes stars larger and less spherical, especially with more arms, matters for designing these materials; the text does not go beyond that scope.
- **Background needed**: - Polymer: a long molecule made of repeated units (monomers).
- Star polymer: several polymer arms joined at one central point; the number of arms is f.
- Polydispersity (PDI): how much arm lengths vary across a sample; PDI = 1 + 1/k, where k is the Schulz-Zimm distribution parameter controlling the spread.
- Size ratio g_c and asphericity A_d: measures of how compact the star is compared with a linear chain, and how far its shape departs from a sphere.
- Conformational universality: the idea that shape measures follow common rules regardless of the details of the model.
- Simulation methods: lattice Monte Carlo (random moves on a grid), molecular dynamics (Newtonian motion of coarse-grained beads), and dissipative particle dynamics (soft beads with fluid-like friction and noise). · level: intermediate

<details><summary>Original abstract</summary>

We study the influence of arm-length polydispersity on conformational properties of star-shaped polymers, focusing on the size ratio $g_c$ and asphericity $A_d$. The molecular weight (number of monomers) for each of the arms is sampled from the Schulz Zimm distribution, characterized by the dispersity parameter $k$ ($\text{PDI} = 1 + 1/k$). We use the continuous chain model approach as well as three distinct simulation methods: lattice Monte Carlo (MC), coarse-grained molecular dynamics (MD), and dissipative particle dynamics (DPD) in order to test whether conformational universality holds in the presence of polydispersity. We find that all methods used are in good quantitative agreement with one another. Our results demonstrate that polydispersity leads to the increase of both the relative size of the polymer and conformational asymmetry, with a stronger effect for stars with a larger number of arms $f$.

</details>

## AI for chemistry and materials

### [Pretrained Machine Learning Potential Descriptors Improve NMR Shielding Predictions for Large Molecules](https://arxiv.org/abs/2612.17999)
*Ryoichi Uchiyama, Yuya Nakajima, Yuta Tanaka et al.* · `physics.chem-ph` · arXiv:2612.17999v1 · relevance 0.25

- **In one sentence**: A graph neural network that predicts NMR shielding constants for 13C and 1H in large molecules gains accuracy when fed atomic descriptors from pretrained machine learning interatomic potentials (eSEN), with comparisons against DFT reference values on 17 larger molecules.
- **In plain words**: The paper looks at predicting how atoms respond in nuclear magnetic resonance (NMR) experiments, a common way chemists identify molecular structures, and does this with machine learning instead of slow quantum calculations. The researchers trained a model on small molecules and fed it descriptors borrowed from a model already trained to describe atomic forces. On 17 larger molecules, this version made smaller errors than the same model without those descriptors, for both carbon and hydrogen atoms in every molecule.
- **Why it matters**: Fast, accurate NMR prediction for large molecules, such as drug candidates, could help chemists check structures without running costly calculations. The text supports the claim of lower errors on these test sets, but says nothing about wider use, and the hydrogen results were mixed, with a simpler local baseline doing better on 11 molecules.
- **Background needed**: - NMR shielding constant: a number describing how an atom's nucleus is shielded by its electrons; it is converted into the chemical shift (in ppm) that chemists read from spectra.
- DFT (density functional theory): a standard, expensive quantum-mechanical calculation used here as the reference answer.
- Graph neural network: a model that treats a molecule as a network of atoms (nodes) and bonds or distances (edges).
- E(n)-equivariant: the model's predictions do not change when the molecule is rotated, reflected or moved.
- Machine learning interatomic potential: a learned model of the forces between atoms; its internal descriptors are reused as input features here.
- MAE (mean absolute error) in ppm: the average size of the prediction error; lower is better.
- QM9NMR: a public dataset of small molecules with computed NMR values, used for training. · level: research-level
- Matched keywords: molecule

<details><summary>Original abstract</summary>

To predict isotropic $^{13}$C and $^{1}$H nuclear magnetic resonance (NMR) shielding constants in larger molecules, we trained an E(n)-equivariant graph neural network (EGNN) on small molecules from QM9NMR, using atomic descriptors from pretrained machine learning interatomic potentials as node features and pairwise descriptor similarities and distances as edge features. With descriptors from the equivariant Smooth Energy Network (eSEN), the model gave a lower mean absolute error (MAE) than the EGNN without descriptors for both nuclei on the QM9NMR test set and all four external data sets, reducing the $^{13}$C MAE from 16.33 to 1.69 ppm for 12 drug molecules. Against density functional theory reference values calculated here for 17 molecules with 25-136 heavy atoms, EGNN-eSEN gave smaller errors for both nuclei in every molecule (per-molecule $^{13}$C MAEs averaged over two training runs, 1.7-20.4 ppm versus 34.5-327 ppm for the EGNN without descriptors). EGNN-eSEN gave $^{13}$C MAEs below 6 ppm for 14 molecules, including gramicidin A (136 heavy atoms), and lower $^{13}$C MAEs than a baseline with local edges and local geometric features for all 17 molecules, whereas the local baseline gave lower $^{1}$H MAEs for 11.

</details>

### [Not How Much, but Where: A Jump-Process Theory of Probability Redistribution and Convergence in Generative Models](https://arxiv.org/abs/2612.18355)
*Nagesh B. E., Jagannath Mondal* · `physics.chem-ph` · arXiv:2612.18355v1 · relevance 0.21

- **In one sentence**: The paper shows that any generative probability path (diffusion, flow, transition, or generator matching) can be rewritten as an effective jump process, and factorizes the rate of change of KL divergence into a redistribution activity term and a redistribution effectiveness term.
- **In plain words**: Generative AI models make images, molecules, and protein shapes by gradually turning random noise into realistic samples, but different model families describe this step in different mathematical languages. This paper proposes a common description: the sampling process is treated as probability "hopping" from places where the density of possible outcomes is falling to places where it is rising. The authors test this on four model families trained on the shapes a small protein (Trp-cage) can take.
- **Why it matters**: A shared, model-agnostic measure could help compare generative models and show where in the sampling process effort is most useful, which matters for molecular and materials modelling where sampling is costly. The text reports the theory and its application to one protein dataset only, so how well it generalises beyond that is not established here.
- **Background needed**: - Generative model: an AI that learns a data distribution and produces new samples from it.
- Sampling as a path: models start from noise and step toward data over a series of time steps.
- Probability density: how likely outcomes are in each region of the space.
- KL divergence: a standard measure of how far one probability distribution is from another (zero when they match).
- Jump process: a random process where changes happen as discrete hops between states, here an effective description, not the models' own mechanism.
- Diffusion, flow matching, and related families: the main training recipes for modern generative models.
- Trp-cage: a small, well-studied protein used as a test system for conformational (shape) ensembles. · level: research-level
- Matched keywords: protein

<details><summary>Original abstract</summary>

Diffusion, flow-matching, transition-matching and generator-matching models generate images, molecules and protein conformations by gradually transforming noise into data. Each family, however, describes this transformation in its own language (stochastic denoising, continuous transport or discrete transitions), so there is no common way to ask how much probability a model moves during sampling, and whether that movement brings it closer to the target. Here we show that any generative probability path can be represented exactly by an effective jump process, in which probability hops from regions whose density is falling to regions whose density is rising. Requiring only the marginal densities, it yields an exact factorization of the rate of change of the Kullback--Leibler divergence into a redistribution activity, which measures how much probability is moved, and a redistribution effectiveness, which measures whether it is moved in the right direction. Applying the theory to four model families trained on the conformational ensemble of the Trp-cage miniprotein, we find that convergence is controlled by effectiveness rather than activity and, for flow, transition and generator matching, is concentrated in a well-defined window at intermediate-to-late sampling times. The framework provides a model-agnostic diagnostic for comparing generative models and for deciding where sampling effort matters.

</details>

## Biochemistry

### [Discovery of BRD1535 as a novel EfpA inhibitor and molecular insight into its mechanism of inhibition in Mycobacterium tuberculosis](https://www.biorxiv.org/content/10.64898/2026.12.10.773018v1)
*Khandelwal, N. K.; Seka, D. J.; Ulrich, R. J. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.10.773018 v1 · relevance 0.08

- **In one sentence**: This paper reports BRD1535, a 4-amino 5-azaindole identified by chemical-genetic profiling in Mycobacterium tuberculosis, confirms it inhibits the essential membrane transporter EfpA, and describes its binding site via a 3.1 Å cryo-EM structure.
- **In plain words**: Tuberculosis still kills many people, and new drugs are needed. The researchers screened compounds against the tuberculosis bacterium and found one, BRD1535, that appears to work by blocking a pump-like protein called EfpA that the bacterium needs to survive. Using genetics, lab tests and imaging of the molecule attached to the protein, they show where it sits and how it blocks the protein's exit path.
- **Why it matters**: Tuberculosis is a leading single-agent infectious killer, so new drug targets and chemical starting points matter. The structure suggests how this compound differs from earlier EfpA inhibitors, which may help guide future drug design, though the text does not show whether it leads to a usable drug.
- **Background needed**: - Mycobacterium tuberculosis (Mtb): the bacterium that causes tuberculosis.
- Small molecule: a drug-like chemical compound, as opposed to a biological drug such as an antibody.
- Chemical-genetic profiling (PROSPECT): testing compounds against many bacterial strains with different gene levels to see which genes a compound affects; the pattern hints at its mechanism.
- Membrane transporter: a protein embedded in the cell wall that moves molecules across the membrane. EfpA is essential to the bacterium.
- Cryo-EM: a method that freezes molecules and images them with electrons to get near-atomic 3D structures. 3.1 Å (angstrom) is about 3.1 ten-billionths of a metre, close to atomic detail.
- Inhibitor: a molecule that slows or blocks a protein's activity. · level: research-level

<details><summary>Original abstract</summary>

Tuberculosis remains a leading cause of death from a single infectious agent, and new small molecules directed against Mycobacterium tuberculosis (Mtb) are urgently needed. Chemical-genetic interaction profiling using the PROSPECT (PRimary Screening Of Strains to Prioritize Expanded Chemistry and Targets) platform, combined with Perturbagen Class (PCL) analysis of PROSPECT signatures, provides a systematic route to identifying novel chemical scaffolds against established targets, with mechanism of action (MOA) encoded within the profiles. Here we applied this approach to identify BRD1535, a 4-amino 5-azaindole and novel inhibitor of the essential membrane transporter EfpA in Mtb. Using genetic, biochemical, and structural approaches, we confirmed EfpA as the cellular target of BRD1535. We further defined the mechanism of inhibition and determined a 3.1 [A] cryo-EM structure of the BRD1535-EfpA complex, revealing that BRD1535 binds within the outer vestibule of the transporter, thereby blocking the substrate translocation path to the extracellular side. This structure provides a molecular explanation for BRD1535 recognition and inhibition of EfpA and distinguishes its binding mode from that of previously described EfpA inhibitors. Together, these findings expand the chemical space available for targeting EfpA and illustrate how chemical-genetic profiling, integrated with structural biology, can accelerate the discovery and mechanistic characterization of new antibacterial agents against essential novel bacterial targets.

</details>

### [Cholesterol deficiency in C. elegans activates MAPKmt signaling to preserve mitochondrial homeostasis](https://www.biorxiv.org/content/10.64898/2026.12.08.772240v1)
*Ben Hamo, O.; Trabelcy, B.; Rani, R. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.08.772240 v1 · relevance 0.05

- **In one sentence**: In C. elegans, cholesterol deficiency activates the mitochondrial p38 MAPK stress pathway (MAPKmt) via KLF-2, with a C4-methyl sterol branch implicated, and shifts mitochondrial lipids and TCA-cycle metabolites, suggesting a succinate-linked HIF-1 protective response.
- **In plain words**: Cells need cholesterol, and when animals have too little of it, their bodies respond in many ways that are not yet well understood. This study used the tiny roundworm C. elegans to show that low cholesterol switches on a stress-defense program inside the mitochondria, the cell's energy-producing parts. The authors also report changes in mitochondrial fats and metabolites, and they suggest a build-up of the molecule succinate may trigger a protective response.
- **Why it matters**: It links cholesterol levels to how mitochondria defend and maintain themselves, a connection that may matter for diseases involving cholesterol or energy metabolism. The text is an abstract only, so the strength of the evidence and how far the findings extend beyond worms cannot be judged from it.
- **Background needed**: - Cholesterol: a fat-like molecule that cells use to build membranes and make hormones; "C4-methyl sterol" refers to a specific chemical branch in its production pathway.
- Mitochondria: the parts of cells that produce most of their energy; they have their own stress-response signals.
- MAPK (p38): a chain of proteins that relays stress signals inside a cell; MAPKmt is the version that works in mitochondria.
- KLF-2 and HIF-1: transcription factors, meaning proteins that switch genes on or off.
- Cardiolipin: a fat found in the inner membrane of mitochondria.
- TCA cycle: a series of chemical reactions in mitochondria that release energy; succinate and fumarate are two of its intermediates.
- C. elegans: a small transparent roundworm widely used in biology to study genes and metabolism. · level: research-level

<details><summary>Original abstract</summary>

Cholesterol deficiency (CD) elicits broad physiological responses, yet the mechanisms underlying these responses remain poorly understood. By combining transcriptomic and genetic analyses in C. elegans, we found that CD activates the protective mitochondrial p38 MAPK stress pathway, MAPKmt, and identified KLF-2 as a previously unrecognized downstream transcription factor in this pathway. A targeted chemical screen revealed that the C4-methyl sterol branch of cholesterol metabolism regulates MAPKmt activation independently of steroid hormone function. Lipidomic profiling of CD animals showed increased cardiolipin, suggesting inner mitochondrial membrane remodeling, while metabolomic profiling identified a TCA-cycle signature consistent with a bottleneck at the succinate-to-fumarate step. HIF-1 target gene induction and increased sensitivity of hif-1 mutants to cholesterol deficiency suggest that succinate accumulation activates a protective HIF-1 response. Together, these findings define a mitochondrial stress-response mechanism linking cholesterol availability to mitochondrial homeostasis, as reflected in the metabolic and energetic state of animals.

</details>

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

### [Leveraging Canopy Position to Reveal Regulators of Photosynthesis in Energy Sorghum](https://www.biorxiv.org/content/10.64898/2026.12.10.772986v1)
*DeSilva, K. K.; Pelech, E. A.; Singh, A. et al.* · `systems biology` · bioRxiv doi:10.64898/2026.12.10.772986 v1 · relevance 0.19

- **In one sentence**: Field study of five energy sorghum accessions comparing upper and lower canopy leaves in shaded and sunlit rows, combining physiology and gene expression to build a regulatory network and test candidate transcription factors for photosynthesis traits.
- **In plain words**: Energy sorghum is a tall crop grown for biofuel, and its yield depends on how well its leaves turn sunlight into sugar. This study sampled leaves at different heights in the plant canopy and from shaded and sunlit rows to see how light and leaf age affect photosynthesis and which genes are switched on or off. The authors used these measurements to map a network of genes and to flag some regulatory genes that may control photosynthesis, then tested a few of them in lab assays and mutant plants.
- **Why it matters**: The text suggests the work could help identify gene regulators to target for improving crop productivity, but it reports only a small set of accessions and does not show that any candidate changes yield in the field. Its relevance to bioenergy breeding is a plausible direction rather than a demonstrated result.
- **Background needed**: - Photosynthesis: the process by which plants convert light, water and carbon dioxide into sugars.
- Canopy: the layered leaves of a crop; lower leaves are often shaded by upper ones.
- Stomatal conductance: how readily leaf pores open to let in carbon dioxide and let out water vapor.
- Gene expression: how actively a gene is turned on to make RNA; measured here across leaves.
- Gene regulatory network: a map of which regulatory genes influence which other genes.
- Transcription factors (TFs): proteins that switch other genes on or off.
- DAP-seq: a lab assay that tests where a transcription factor binds DNA.
- Mutants: plants with altered genes, used to check a gene's role.
- C4 crop: a plant type with a photosynthesis pathway suited to hot, bright conditions; sorghum is one. · level: research-level

<details><summary>Original abstract</summary>

Energy sorghum (Sorghum bicolor) is a C bioenergy crop whose productivity relies on photosynthesis throughout the canopy. Yet the regulatory networks coordinating photosynthesis across canopy positions remain largely unknown. In five accessions of field-grown energy sorghum, we sampled upper and lower canopy leaves from shaded and sunlit rows to separate the effects of light and leaf age on photosynthesis. Photosynthetic efficiency was jointly shaped by light and leaf age, whereas stomatal conductance was primarily driven by genotype. Likewise, gene expression was governed by both light and leaf age, with photosynthesis-related genes downregulated in shaded leaves. Integrating gene expression and physiology, we built a gene regulatory network and ranked transcription factors (TFs) by their predicted influence on photosynthetic traits. In vitro TF-binding assays (DAP-seq) supported network-predicted targets of SbEREB109, SbbHLH102 and SbMYB103 within trait subnetworks, and mutants of SbARR29, SbWHIRLY2, SbC3H27 and SbGLK14 were altered in traits they were predicted to regulate. Together, our work maps the regulatory network underlying light-limited photosynthesis across the sorghum canopy and illustrates how trait-focused network analysis can identify putative regulators of complex photosynthetic traits to target for improving productivity.

</details>

### [Structure-based prediction of kinase signalling across evolution](https://www.biorxiv.org/content/10.64898/2026.12.10.772706v1)
*Basu, S.; Zielinski, M.; Assael, Y. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.10.772706 v1 · relevance 0.09

- **In one sentence**: AlphaFold Kinome (AFK) is an AlphaFold 3-derived model that predicts which kinase acts on which phosphosite from 3D structure, with calibrated probabilities and site-level trust scores, and transfers across eukaryotic species.
- **In plain words**: Cells control their behaviour by attaching phosphate tags to proteins, and enzymes called kinases do the tagging, but most of these tagging sites still have no known kinase. This paper presents a tool that predicts which kinase tags which site by looking at the three-dimensional shape of the kinase and its target, rather than relying mainly on short sequence patterns. The authors report that it beats older peptide-based screens and sequence-based deep-learning models for serine and threonine sites, works across distantly related species, and that they released predictions for human and five model organisms.
- **Why it matters**: Most phosphosites lack an assigned kinase, so a method that predicts these links with reliability scores could help researchers choose which signalling connections to test. The text reports in vivo validation of some predicted mitotic substrates in a cross-species setting, but the wider impact on biology is not yet shown by this summary alone.
- **Background needed**: - Phosphorylation: adding a phosphate group to a protein, often switching its activity, location, or partners on or off.
- Kinase: an enzyme that performs phosphorylation on specific target sites (substrates).
- Kinase-substrate interaction (KSI): a pairing of a kinase with a site it phosphorylates.
- Phosphosite: a specific amino acid position (serine, threonine, or tyrosine) that can be phosphorylated.
- Position-specific scoring matrix: a table of residue preferences around a site, traditionally built from experiments; it assumes each position acts independently.
- AlphaFold: a deep-learning system that predicts 3D protein structures from sequence.
- Zero-shot transfer: applying a model to new species or cases without additional training on them.
- Calibrated probability: a predicted likelihood whose numbers match observed frequencies of being correct.
- Fission yeast: a single-celled model organism used widely in cell biology. · level: research-level

<details><summary>Original abstract</summary>

Cellular signalling networks enable eukaryotic cells to process information and coordinate decisions. Central to these networks are protein kinases, enzymes that phosphorylate specific substrates to modulate their activity, localisation and interactions in response to stimuli. Mapping kinase-substrate interactions (KSIs) remains challenging because experimental characterisation is laborious. This has left most phosphosites without a known kinase. Existing predictors rely largely on experimentally derived position-specific scoring matrices, which assume positional independence within short motifs, cannot score kinases without experimental profiling and lack reliability scores. Here we present AlphaFold Kinome (AFK), an AlphaFold 3-derived architecture that predicts KSIs from 3D structural representations. By capturing active-site complementarity and distal selectivity determinants, AFK outperforms peptide-specificity screens and sequence-based deep-learning models in recovering serine/threonine KSIs. Alongside calibrated interaction probabilities, AFK provides site-level trust scores separating high-confidence from uncertain phosphosites. Integrating AFK predictions into agentic analyses can help interpret signalling associations in vivo. Cross-species predictions transfer zero-shot across divergent eukaryotes, recovering canonical pathways in fission yeast and identifying unannotated mitotic substrates validated in vivo. We release kinome-wide predictions across human and five model organisms in the AlphaFold Protein Structure Database for systematic interrogation of eukaryotic signalling.

</details>

## Neuroscience

### [Excitatory and inhibitory spike timing dependent plasticity shape motif evolution and computations in recurrent networks](https://www.biorxiv.org/content/10.64898/2026.12.07.772138v1)
*Mobille, Z.; Singhal, N.; Linkel, L. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.07.772138 v1 · relevance 0.07

- **In one sentence**: Extends a mean-field theory of two-synapse motif evolution under excitatory STDP to recurrent excitatory-inhibitory networks with both excitatory and inhibitory STDP, driven by spatially correlated stimuli, and checks it against Erdős–Rényi simulations and connectomes of rat visual cortex and fly central complex.</one_liner>
<parameter name="plain">Brain circuits are made of excitatory cells that drive activity and inhibitory cells that hold it in check, and the connections between them change with experience through spike-timing dependent plasticity (STDP). This paper asks how both kinds of change, together with the correlation between the inputs a network receives, reshape small repeated wiring patterns, called motifs, of two connections. The authors report that even small amounts of stimulus correlation can change the outcome compared with independent inputs, and that the direction of change depends on how common each motif is in the network.
- **Why it matters**: It links how synapses learn, the statistics of real sensory input, and the wiring patterns of actual brains, and the theory is said to match simulations and two real connectomes. Its reach beyond these models is not established by the text.
- **Background needed**: - Recurrent network: neurons whose outputs feed back into one another.
- Excitatory vs. inhibitory neurons: excitatory cells push neighbours toward firing; inhibitory cells suppress them.
- STDP: a synapse strengthens or weakens depending on the relative timing of the spikes on either side of it.
- Motif: a small, recurring wiring pattern, here one involving two connections.
- Mean-field theory: a simplified mathematical approach that tracks average behaviour instead of every neuron.
- Stimulus correlation: how similar the inputs to different neurons are over time.
- Erdős–Rényi network: a random network with connections placed at random, used as a baseline.
- Connectome: a map of the actual connections among neurons in a real brain or animal. · level: research-level

<details><summary>Original abstract</summary>

Networks of excitatory and inhibitory neurons (E-I networks) in the brain exhibit non-random structure and are dynamic at the level of both neural activity and plastic synapses. Spike-timing dependent plasticity (STDP) is a powerful mechanism for enabling computations and creating favorable dynamical regimes in small circuits and large networks. It has been shown that excitatory STDP (eSTDP) is able to modify the structure of recurrent neural networks at the level of large neural assemblies as well as in local microcircuits or "motifs" of neurons connected by one or two synapses, embedded in the larger network. Our understanding of the effects that inhibitory STDP (iSTDP) has on the resulting dynamics of 2-synapse motifs in recurrent E-I networks, however, is comparably limited. To this end, we extend a previously developed mean-field theory for 1- and 2-synapse motif evolution in purely excitatory networks with eSTDP receiving uncorrelated stimuli to the case of E-I networks with both excitatory and inhibitory STDP that are driven by stimuli with varying degrees of spatial correlations. We find that small amounts of correlation in the external stimulus can induce qualitatively different outcomes for the evolution of two-synapse motif strengths, as compared to the case of independent stimuli. The direction of these motif strength dynamics are shown to depend on the frequency of underlying motifs in the network's topology. Our theory agrees with simulations on Erd[o]s--Renyi networks and predicts motif strength dynamics in networks with more realistic topologies including rat visual cortex and fly central complex. The anatomical changes induced by plasticity are shown to be associated with changes to local and global computations by the network. Altogether, our results reveal how cell-type specific plasticity, stimulus correlations, and network topology jointly shape the evolution of motifs and their associated computations in recurrent networks, providing insight into how biological learning and naturalistic stimulus statistics sculpt synaptic connectivity, and in turn, influence network computation.

</details>

### [The catechol structure of catecholamines rescues memory and synaptic function by reducing amyloid burden in an Alzheimer's disease mouse model](https://www.biorxiv.org/content/10.64898/2026.12.08.772097v1)
*Hernandez-Ortiz, E.; Galvez-Marquez, D. K.; Landa-Navarro, L. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.08.772097 v1 · relevance 0.07

- **In one sentence**: In 12–14-month-old 3xTg-AD mice, systemic catechol treatment for 20 days reduced hippocampal amyloid-beta, improved spatial memory and Schaffer collateral-CA1 synaptic plasticity, and raised basal extracellular dopamine, with intrahippocampal catechol or dopamine lowering amyloid-beta within 24 hours.
- **In plain words**: Alzheimer's disease is marked by sticky clumps of a protein called amyloid-beta that build up in the brain and disrupt the connections between nerve cells. This study tested whether a chemical piece found in brain messengers like dopamine, called a catechol, could reduce those clumps and help memory in a mouse model of the disease. The authors report that treated mice had less amyloid in the hippocampus (a memory center), performed better on a spatial memory task, and showed improved nerve-signal strength, though the summary alone does not show how large these effects were.
- **Why it matters**: Most approaches so far have focused on clearing amyloid, and this work proposes that a natural molecule could both reduce amyloid and support brain signalling. Whether this carries over to people is unknown, since the evidence comes from a single mouse model and a short treatment course.
- **Background needed**: - Alzheimer's disease: a brain disease with progressive memory loss, linked to buildup of amyloid-beta protein clumps.
- Amyloid-beta: a protein fragment that can clump into plaques that harm nerve cell connections.
- 3xTg-AD mice: a genetically altered mouse strain that develops amyloid pathology and memory problems, used as a preclinical model.
- Hippocampus: a brain region essential for forming new memories.
- Catecholamines (such as dopamine): chemical messengers that regulate attention, mood, and synaptic plasticity; the catechol group is a shared chemical structure in them.
- Synaptic plasticity / Schaffer collateral-CA1 pathway: the strengthening and weakening of connections between nerve cells, measured here in a hippocampal circuit and used as a proxy for learning ability.
- Extracellular dopamine: dopamine present outside cells, measured here as an indicator of signalling activity.
- In vitro vs. in vivo: lab-dish results versus results in living animals; earlier catechol effects were shown only in vitro. · level: research-level

<details><summary>Original abstract</summary>

Aims: Recent advances in immunotherapy for Alzheimer's disease (AD) have demonstrated the feasibility of reducing amyloid-beta deposits. Expanding strategies that integrate amyloid modulation with synaptic support may further enhance functional outcomes. Endogenous molecules capable of modulating amyloid-beta; aggregation represent a promising approach. Catecholamines, regulators of cognition and synaptic plasticity, contain a catechol moiety shown in vitro to interfere with amyloid-beta; aggregation and other misfolded proteins. Whether these effects translate into effective amyloid-beta; reduction and cognitive improvement in preclinical AD models remains unclear. Objective: To evaluate the effects of systemic catechol treatment on amyloid-beta; burden and memory performance in the triple transgenic AD (3xTg-AD) old mouse model. Methods: Experiments were conducted in 12-14-month-old 3xTg-AD mice and wild-type controls. 3xTg-AD mice received systemic catechol treatment for 20 days 3xTg-AD mice received systemic catechol treatment for 20 days. Hippocampal amyloid-beta; burden, spatial memory, synaptic plasticity in the Schaffer collateral-CA1 pathway, and basal hippocampal extracellular dopamine levels were assessed. In a complementary acute experiment, catechol or dopamine was infused directly into the hippocampus, and local amyloid-beta; burden was quantified 24 hours later. Results: Systemic catechol treatment reduced hippocampal amyloid-beta; levels, improved spatial memory, restored synaptic plasticity in a dose-dependent manner, and increased basal hippocampal extracellular dopamine. Intrahippocampal catechol or dopamine reduced amyloid-beta; accumulation within 24 hours. Conclusions: Catechol decreases amyloid pathology while enhancing catecholaminergic activity to support cognitive function, representing a therapeutic strategy linking amyloid reduction with functional recovery.

</details>

## Genetics and genomics

### [Environment associations and genetic diversity reveal vulnerability to global change for a widespread tree species at risk](https://www.biorxiv.org/content/10.64898/2026.12.10.772959v1)
*LoPiccolo, K. R.; Touchette, L.; Smith, Z. C. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.10.772959 v1 · relevance 0.15

- **In one sentence**: Population genomics of black ash (Fraxinus nigra, 76,195 SNPs from ddRADseq) combines above- and below-ground environmental gradients, genomic offset projections, and genetic diversity metrics into a population genetic vulnerability index.
- **In plain words**: This paper looks at black ash, a wetland tree in North America that is critically endangered and under threat from climate change and the invasive emerald ash borer beetle. The researchers sampled DNA across the tree's range and checked how its genetic makeup relates to both air-based climate and soil or ground-water conditions. They found the eastern populations, especially in Nova Scotia and Newfoundland, face the largest projected mismatch with future conditions and show signs of low genetic diversity, which may limit their ability to adapt.
- **Why it matters**: The work offers a way to rank populations of a threatened species for conservation by combining genetic health with predicted environmental mismatch, which is relevant to wider efforts to protect species under climate change. Its practical value depends on how well the projections hold up, which the summary alone does not show.
- **Background needed**: - Genomic offset: a projected measure of how far a population's current genetic makeup would need to shift to match future climate, if it adapted perfectly.
- SNPs: single-letter differences in DNA sequence used as genetic markers; ddRADseq is a reduced-representation method for sequencing many of them cheaply.
- Genetic diversity, inbreeding, and effective population size: indicators of how much genetic variation a population holds, how related its parents are, and how many individuals effectively contribute genes; low values suggest less capacity to adapt.
- Above- vs below-ground gradients: air climate (temperature, precipitation) versus soil and moisture conditions around roots.
- Emerald ash borer: an invasive insect that has killed large numbers of ash trees in North America. · level: research-level

<details><summary>Original abstract</summary>

Predicting population genetic vulnerability to climate change requires quantifying genotype-environment relationships and assessments of the evolutionary potential populations may have to modify those relationships. These assessments often emphasize the relationship between standing genetic variation and above-ground climatic gradients to project genomic offset. However, integrating above- and below-ground genotype-environment associations with estimates of evolutionary potential may identify populations where environmental mismatch coincides with reduced adaptive capacity. Critically endangered black ash (Fraxinus nigra), a widespread, foundational wetland tree threatened by climate change and the invasive emerald ash borer, provides a model system to investigate how integration of population genomics with above- and below-ground environments can identify populations of conservation concern. We characterized genomic structure and population genetic diversity for black ash across its distribution using 76,195 SNPs from ddRADseq. We evaluated the contributions of above- and below-ground environmental gradients to genomic variation and used those relationships to project potential genomic offset under future climates. To identify priorities for regional species conservation, we developed a population genetic vulnerability index combining genetic diversity, inbreeding, effective population size, and genomic offset projections. Genomic structure followed a longitudinal gradient, with above- and below-ground environments influencing the distribution of genomic variation. Below-ground gradients increased the discrepancy between genomic composition projections, particularly in the species' northeastern range, indicating that inclusion of below-ground gradients can modify above-ground genomic turnover projections. Genomic offset was greatest in eastern populations, particularly in Nova Scotia and Newfoundland, where contemporary genomic composition was associated with moisture gradients and is projected to change. These populations also exhibited reduced genetic diversity, smaller effective population size, and increased inbreeding, suggesting reduced evolutionary potential. Overall, integrating population genetic metrics with genomic offset identified populations and regions where limited evolutionary potential coincided with mismatch to future environmental change, informing conservation action for a widespread species at risk.

</details>

### [Comprehensive Performance Evaluation of Emerging Long-Read Sequencing Technologies](https://www.biorxiv.org/content/10.64898/2026.12.11.773206v1)
*Wang, Y.; Cao, S.; Wang, H. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.11.773206 v1 · relevance 0.10

- **In one sentence**: A benchmark comparing the CycloneSEQ long-read sequencer with Oxford Nanopore and PacBio HiFi on the HG002 reference genome, across read quality, genome alignment, variant calling, depth, and haplotype phasing.
- **In plain words**: Researchers compared three machines that read long stretches of DNA, using a well-studied reference human sample. They checked how well each one finds small and large genetic changes and how long, accurately linked stretches of DNA each one can assemble. The three platforms performed broadly similarly on many measures, with each leading in different areas.
- **Why it matters**: Choosing the right sequencing platform and depth affects how reliably clinical and research teams can find structural variants and phase genes. The paper offers a reusable benchmarking framework, though its results come from a single reference sample, so they may not generalize.
- **Background needed**: - Long-read sequencing reads DNA in pieces thousands to millions of bases long, versus a few hundred for older methods.
- HG002 is a standard reference human genome sample used to test sequencing accuracy.
- Variants are differences from the reference: single-letter changes (SNVs), small insertions/deletions, and large structural variants.
- F1 score combines precision and recall into one 0 to 1 accuracy measure; higher is better.
- Phasing means assigning variants to the chromosome copy they sit on; phase-block N50 measures how long those linked stretches are.
- Sequencing depth (for example 30x) is the average number of times each DNA position is read. · level: research-level

<details><summary>Original abstract</summary>

Background How CycloneSEQ compares with established long-read sequencing platforms across variant classes and sequencing depths remains poorly characterized. Using the human reference sample HG002, we benchmarked CycloneSEQ against Oxford Nanopore Technologies (ONT) and Pacific Bioscience (PacBio) HiFi across read characteristics, genome alignment, variant detection, and haplotype phasing. Results The three platforms showed broadly similar genome coverage and performance in detecting single-nucleotide variants. At 30x, median F1 scores for structural variant detection in the Challenging Medically Relevant Genes benchmark were 0.838 for CycloneSEQ, 0.840 for ONT, and 0.835 for HiFi. In the refined whole-genome analysis, ONT achieved the highest structural variant F1 scores and also produced the longest reads overall. HiFi had the highest read-level accuracy and performed best in detecting small insertions and deletions. With LongPhase, raw phase-block N50 was highest for CycloneSEQ (2.124 Mb), followed by ONT (1.335 Mb) and HiFi (0.535 Mb), whereas HiFi achieved the highest phasing accuracy. Gains from additional sequencing depth began to diminish at intermediate depths, and depth requirements varied by variant class. Parameter tuning yielded modest improvements that varied among callers. Conclusions On HG002, CycloneSEQ generated long phase blocks and detected structural variants in challenging genes with F1 scores close to those of established platforms. Our reusable benchmarking framework can guide platform and sequencing depth selection for specific variant detection and phasing tasks.

</details>

## Cell and molecular biology

### [Mapping Stem Cell Extracellular Vesicle Recipients Reveals Age-Dependent Retargeting](https://www.biorxiv.org/content/10.64898/2026.12.10.772984v1)
*Thomas, N. T.; Saliu, T. P.; Walton, B. J. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.10.772984 v1 · relevance 0.20

- **In one sentence**: A computational framework maps which cells in vivo receive extracellular vesicles from muscle stem cells, showing that in aged and mechanically overloaded muscle the targeting of these vesicles shifts toward monocytes and macrophages rather than EV production declining.
- **In plain words**: Muscle stem cells send tiny packets of molecular messages, called extracellular vesicles, to nearby cells. This paper asks whether muscle aging weakens that messaging because the stem cells make fewer packets, or because the packets end up going to the wrong cells. The authors built a method that corrects for how common each cell type is, and found that aged muscle still makes the packets but sends them mostly to immune cells such as monocytes and macrophages.
- **Why it matters**: It suggests that stem cell aging may be a problem of where signals are delivered rather than how many are made, which would change how researchers think about treating age-related tissue decline. The text does not show whether correcting the targeting would improve muscle function, so that link remains open.
- **Background needed**: - Stem cells can renew and repair tissue; with age, this ability declines.
- Extracellular vesicles (EVs) are tiny membrane-wrapped sacs that cells release, carrying proteins, RNA and other molecules to other cells.
- "Recipient" cells are the cells that take up these vesicles.
- Targeting preference: whether vesicles reach a cell type more often than its share of the tissue would predict; the framework is designed to separate this from simple cell abundance.
- Single-cell atlas: a map that profiles individual cells, here to show which cell types receive vesicles.
- Monocytes and macrophages are immune cells; macrophages engulf debris (phagocytosis) and drive inflammation.
- Mechanical overloading (MOV) is an experimental model that mimics the stress of exercise on muscle.
- The abstract is a summary only; methods, sample sizes and effect sizes are not given here. · level: research-level

<details><summary>Original abstract</summary>

Aged stem cells show impaired tissue maintenance, potentially reflecting disruptions in the intercellular communication that coordinates tissue homeostasis. Extracellular vesicles (EVs) are important mediators of this communication, carrying molecular signals from stem cells to surrounding recipient cells to influence tissue function. However, whether age-related changes in EV communication arise from reduced EV production or altered delivery to recipient cell populations remains unclear. We developed a computational framework that distinguishes genuine EV targeting preferences by accounting for cell abundance, generating a single-cell atlas of stem cell EV recipients in vivo. Applying this to muscle stem cells, we reveal that aged tissue maintains EV production while recipient targeting becomes corrupted. Monocytes and macrophages become the dominant EV recipients in aged muscle, and recipients in aged exercise-mimicking mechanically overloaded (MOV) muscle are enriched for phagocytic and inflammatory programs. MOV partially corrects mistargeting in select populations. These findings reframe stem cell aging from reduced EV production to corrupted targeting and provide a quantitative approach for mapping EV communication across stem cell systems.

</details>

### [CD82 assembles a cell polarity protein complex that enhances myofiber repair and protects dystrophic muscle from damage](https://www.biorxiv.org/content/10.64898/2026.12.10.772909v1)
*Zhu, K.; Voshall, A.; Zhao, V. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.10.772909 v1 · relevance 0.16

- **In one sentence**: In mouse and human muscle stem cells, the tetraspanin CD82 forms a polarity-linked protein complex with dystrophin, PTPN4, p38γ and PARD3, and overexpressing CD82 in dystrophic mdx5cv mouse muscle stem cells improves differentiation, myofiber repair and muscle pathology.</one_liner>
<parameter name="plain">Duchenne muscular dystrophy is a severe inherited disease in which muscle fibers progressively break down because of faulty dystrophin protein. This paper looks at a different angle: how muscle stem cells, which repair damaged fibers, polarize and divide, and whether a protein called CD82 can help those stem cells make new muscle. The authors report that boosting CD82 in dystrophic mouse stem cells improved their ability to form fibers, made muscle more resistant to contraction-induced injury, and improved muscle pathology.
- **Why it matters**: Most DMD approaches aim to replace or restore dystrophin, so a route to better muscle repair that does not depend on dystrophin is of interest as a possible therapeutic target. The text presents this as a potential target only; it does not show a treatment, and the findings come from mouse experiments plus human cell comparisons.
- **Background needed**: - Duchenne muscular dystrophy (DMD): an inherited disease caused by mutations in the dystrophin gene, leading to progressive muscle weakness.
- Dystrophin: a protein that helps hold muscle fibers together and stable during contraction.
- Muscle stem cells (satellite cells) and their progenitors: cells that repair muscle by dividing, specializing and fusing into myofibers.
- Cell polarity and asymmetric division: a cell organizes its internal parts to one side, so that when it divides the two daughter cells get different fates.
- Tetraspanins: membrane proteins that organize other proteins into clusters on the cell surface; CD82 is one example.
- mdx5cv mouse: a genetically modified mouse model of dystrophic muscle disease used for testing.
- Kinases and phosphatases: enzymes that add or remove phosphate groups, switching other proteins on or off. · level: research-level

<details><summary>Original abstract</summary>

Duchenne muscular dystrophy (DMD) originates from mutations in the dystrophin gene. The dystrophin protein is known to stabilize mature muscle fibers, but in muscle stem cells it has been associated with polarity establishment, a process which is severely affected in dystrophic muscle. Here we identify a previously unrecognized protein complex, including the tetraspanin CD82, that enhances dystrophic progenitor differentiation and myofiber stability in vivo. In unaffected mouse and human muscle stem cells, CD82 binds dystrophin, the phosphatase PTPN4 and the kinase p38 {gamma} through polarized interactions, which are all altered in human DMD progenitors. CD82 also binds the polarity protein PARD3, which segregates with committed progenitors during asymmetric muscle stem cell division and are conducive with enhancing muscle repair. Binding of CD82 with PARD3 is unaltered in human DMD muscle cells. Overexpression of CD82 in dystrophic muscle stem cells in vivo enhances myogenic differentiation and fusion into myofibers, increases resistance to contraction-induced injury, and improves muscle pathology in mdx5cv mice. These findings support CD82 as a potential therapeutic target for improving muscle regeneration in DMD, independent of dystrophin replacement.

</details>

## Immunology and microbiology

### [Ligation of Wall Teichoic Acids into the Staphylococcus aureus cell envelope, and the role of TcaA.](https://www.biorxiv.org/content/10.64898/2026.12.09.772542v1)
*Fenn, S.; Palk, N.; Massey, R. C.* · `microbiology` · bioRxiv doi:10.64898/2026.12.09.772542 v1 · relevance 0.10

- **In one sentence**: The paper shows that the Staphylococcus aureus protein TcaA attaches wall teichoic acids to peptidoglycan independently of the LCP enzyme family, acting as a magnesium-dependent pyrophosphatase whose pocket mutations impair this ligation.
- **In plain words**: Bacteria like Staphylococcus aureus wrap themselves in a tough outer wall made of sugar-based layers, and attaching one of those layers (wall teichoic acids) to the main wall scaffold is key to their strength and ability to cause disease. Researchers found that a protein called TcaA helps do this job without the usual enzyme family thought to handle it. When they removed TcaA from bacteria that also lacked those usual enzymes, the bacteria could no longer attach these wall pieces at all.
- **Why it matters**: Bacterial cell walls are a long-standing target for antibiotics, and this work points to a specific protein that could be a narrow-spectrum drug target against a dangerous pathogen. The text does not report any drug testing, so the antimicrobial potential remains a proposal rather than a demonstrated result.
- **Background needed**: - Staphylococcus aureus is a common bacterium that can cause serious infections, including antibiotic-resistant strains.
- Peptidoglycan (PG) is a mesh-like sugar-and-peptide layer that forms the core of the bacterial cell wall.
- Wall teichoic acids (WTA) are sugar-phosphate chains attached to that wall; they help with structure, resistance and virulence.
- LCP enzymes (LytR-CpsA-Psr family) are the enzymes traditionally thought to link WTA to peptidoglycan.
- A pyrophosphatase is an enzyme that breaks down pyrophosphate, a pair of linked phosphate groups; many such enzymes need magnesium to work.
- Mutagenesis means altering specific amino acids to test whether they are needed for a protein's function.
- A narrow-spectrum antimicrobial would kill or block a limited range of bacteria rather than many kinds. · level: research-level

<details><summary>Original abstract</summary>

Staphylococcus aureus relies on a complex cell envelope containing peptidoglycan (PG) and wall teichoic acids (WTA) that are essential for structural integrity, antimicrobial resistance, and virulence. While WTA ligation to PG is traditionally attributed to the LytR-CpsA-Psr (LCP) enzyme family, loss of the TcaA protein also reduces WTA incorporation through an unknown mechanism, impairing pathogenicity. Here, we show that TcaA promotes WTA ligation independently of LCP enzymes. Protein interaction and binding assays demonstrate that TcaA binds both PG and WTA and associates with late-stage WTA/PG biosynthetic machinery, including Tar enzymes, LCPs, and penicillin-binding proteins. Structural modelling and mutagenesis identified a magnesium-binding pocket (Asn104, Asp107, Glu110, Phe216) required for function. Recombinant TcaA displays magnesium-dependent pyrophosphatase activity that is markedly reduced by mutations in this pocket. Importantly, although an lcpABC triple mutant retains residual envelope WTA, deletion of tcaA in an LCP-null background completely abolishes WTA ligation and intensifies cell-wall stress responses. These findings identify TcaA as an LCP-independent pyrophosphatase required for WTA ligation and a potential narrow-spectrum antimicrobial target.

</details>

### [The nuclear speckle scaffold SRRM2 controls STAT2 splicing and innate immune gene expression during viral infection](https://www.biorxiv.org/content/10.64898/2026.12.08.772343v1)
*Tokamov, S. A.; Sarkar, R.; Jeltema, D. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.08.772343 v1 · relevance 0.10

- **In one sentence**: Depleting the nuclear speckle scaffold protein SRRM2 in cells reduces interferon-stimulated gene expression and boosts KSHV replication, via increased retention of the STAT2 terminal intron that produces a dominant-negative STAT2 variant, with UBA7 identified as a key antiviral factor.
- **In plain words**: Cells contain small non-membrane blobs in their nucleus called nuclear speckles, which help control which genes get read and how their messages are edited. This paper tests what happens to the innate immune alarm system when a core speckle protein, SRRM2, is rapidly removed, both during interferon treatment and during infection with Kaposi's sarcoma-associated herpesvirus. The authors report that losing SRRM2 weakens the expression of many antiviral genes and lets the virus replicate more, partly because a STAT2 gene keeps a piece of RNA that should have been cut out, producing a faulty protein.
- **Why it matters**: It links a structural feature of the cell nucleus to the body's antiviral defenses through a specific step, RNA splicing of STAT2, which may be a useful point of immune control. The text does not show how broadly this applies beyond the cell systems and virus studied, so its wider significance remains to be tested.
- **Background needed**: - Interferons are signaling proteins that switch on hundreds of interferon-stimulated genes (ISGs) to fight viruses.
- STAT2 is a signaling protein that relays the interferon signal; a faulty version can block the response.
- Splicing is the cell's process of cutting introns (non-coding pieces) out of RNA copies of genes before they become proteins; retaining an intron can create a broken protein.
- Nuclear speckles are membraneless compartments in the cell nucleus that concentrate splicing and gene-regulation machinery.
- SRRM2 is a structural scaffold protein of nuclear speckles; a degron tag lets researchers rapidly destroy the protein.
- UBA7 is an enzyme needed to attach the ISG15 protein tag to other proteins as part of antiviral defense.
- KSHV is a herpesvirus linked to Kaposi's sarcoma; its lytic phase produces new virions (virus particles). · level: research-level

<details><summary>Original abstract</summary>

Nuclear speckles are dynamic membraneless organelles that integrate multiple gene regulatory activities. During infection, they undergo dramatic remodeling and localize near viral replication compartments. Here, we investigated their role in the innate immune response by fusing a degron tag to SRRM2, a core nuclear speckle scaffold protein, at its endogenous locus to enable rapid depletion. Loss of SRRM2 during interferon treatment or lytic Kaposi's sarcoma-associated herpesvirus (KSHV) infection significantly downregulated interferon-stimulated genes (ISGs) and enhanced viral replication. This resulted from increased retention of the terminal intron in STAT2, generating a truncated, dominant-negative STAT2 variant. One of the most strongly downregulated ISGs was UBA7, the E1 enzyme required for ISG15 conjugation to substrate proteins as part of the antiviral response, which played a prominent role in restricting KSHV virion production. These findings link nuclear speckles to innate immunity and highlight STAT2 splicing as a critical point of immune control.

</details>

## Cancer biology

### [Transcriptional and epigenomic landscape of a CSC-enriched paclitaxel-resistant ER+ breast cancer cell line](https://www.biorxiv.org/content/10.64898/2026.12.10.772971v1)
*Truong, T. H.; Anderson, R.; Trousdell, M. C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.10.772971 v1 · relevance 0.06

- **In one sentence**: In a paclitaxel-resistant, cancer-stem-cell-enriched ER+ breast cancer model, the authors map how the coregulators PELP1 and SRC-3 co-occupy chromatin and how PR and STAT3 signaling appear to sustain tumorsphere formation.
- **In plain words**: Breast cancers that respond to hormone therapy can still come back after chemotherapy, and a small population of stem-like cells is thought to drive this. This study grew a chemotherapy-resistant breast cancer cell line enriched for these stem-like cells and examined which gene-control switches are active in them. The authors found that two helper proteins, PELP1 and SRC-3, sit together on many regulatory regions, while the progesterone receptor (PR) and STAT3 signaling are raised and help keep the stem-like cells growing in culture.
- **Why it matters**: It points to a possible target, the PELP1/SRC-3 coregulator axis together with PR and STAT3, for overcoming therapy resistance and metastasis. The text reports mouse and cell results only, and the clinical link rests on a 20-gene signature in public survival datasets, so translation to patients is unproven.
- **Background needed**: - ER+ breast cancer: a subtype whose growth is driven by estrogen receptor, treated with hormone drugs.
- Paclitaxel: a chemotherapy drug that stops cells from dividing; resistance means tumor cells survive it.
- Cancer stem-like cells (CSCs): a small subpopulation thought to seed relapse and spread; tumorspheres (cells grown as floating clusters) are a lab test for them.
- Coregulators (PELP1, SRC-3): helper proteins that work with hormone receptors to switch genes on or off.
- Progesterone receptor (PR) and STAT3/STAT5: transcription factors, proteins that bind DNA and control gene activity.
- Epigenomic landscape: the map of which DNA regions are open or bound by proteins, here measured by RNA-seq, ATAC-seq and CUT&RUN.
- siRNA knockdown: a method to switch off a specific gene to test whether it is needed. · level: research-level

<details><summary>Original abstract</summary>

Background: Therapy resistance is a major clinical challenge in estrogen receptor-positive (ER+) breast cancer. Nuclear receptor (NR) coregulators PELP1 and SRC-3 exhibit nuclear and cytoplasmic functions that promote endocrine/chemotherapy resistance and breast cancer stem-like cell (CSC) phenotypes. We previously demonstrated that PELP1/SRC-3 cytoplasmic and nuclear complexes are enriched in therapy-resistant ER+ breast cancer. Here, we investigate how PELP1, SRC-3, ER, and progesterone receptor (PR) signaling cooperate to drive paclitaxel resistance (TaxR). Methods: We utilized a TaxR MCF7 model enriched for CSCs. The mouse mammary intraductal (MIND) model was used to assess tumor growth and metastasis. We integrated RNA-seq, ATAC-seq, and CUT&RUN (targeting PELP1, SRC-3, ER, and PR) to characterize the epigenomic landscape. Phenotypic validation was performed using tumorsphere assays and siRNA-mediated knockdown. Results: In vivo studies showed that TaxR MIND xenografts do not increase primary tumor burden, but do exhibit increased circulating tumor cells, indicative of higher metastatic potential. RNA-seq of TaxR CSC-enriched tumorspheres revealed upregulation of genes associated with paclitaxel resistance (e.g., ABC transporters, tubulins, Hippo signaling). Based on these genes, we identified a 20-gene signature associated with decreased recurrence-free and overall survival in clinical datasets using KM Plotter. Comparison with cytoplasmic PELP1 models identified 114 overlapping genes linked to NR signaling, inflammatory response, and epithelial-mesenchymal transition. CUT&RUN profiling identified enriched chromatin co-occupancy between PELP1 and SRC-3 in TaxR cells at selective regulatory regions. In contrast, mapping of PR occupancy defined a unique and non-overlapping genomic landscape, independent of PELP1/SRC-3, and enriched in a putative STAT1/3/5 DNA motif, suggesting an alternative transcriptional program linked to CSCs. RPPA and mass cytometry analysis confirmed upregulation of PR and STAT3 proteins in TaxR cells. Functional assays showed that both PR and STAT3 knockdown significantly inhibited tumorsphere formation, confirming their role in maintaining the CSC population. Conclusions: Our findings suggest that PELP1 and SRC-3, in coordination with reprogrammed PR and STAT3 signaling, drive the epigenetic landscape of therapy-resistant ER+ breast cancer. This study identifies a critical coregulator axis promoting CSC expansion. Targeting these vulnerabilities offers a potential strategy to overcome therapy resistance and prevent metastasis.

</details>

### [Oncogenic KRAS Promotes Desmoplastic and Immune Suppressive Remodeling Through CD73-Adenosine Signaling in Intrahepatic Cholangiocarcinoma](https://www.biorxiv.org/content/10.64898/2026.12.07.771986v1)
*Turabi, K.; Singh, K.; Caffrey, T. C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.07.771986 v1 · relevance 0.04

- **In one sentence**: In a mouse model of intrahepatic cholangiocarcinoma (a bile-duct liver cancer), oncogenic KRAS was linked to higher CD73 expression, and CD73-generated adenosine and its A2B receptor were tied to fibroblast activation, collagen deposition, and immune-suppressive myeloid features.
- **In plain words**: This study looks at a liver bile-duct cancer that is hard to treat and is surrounded by dense scar-like tissue and a weakened immune response. The researchers used mice in which a cancer-driving KRAS gene could be switched on to different degrees, and found that stronger KRAS activity made tumors more aggressive and raised a protein called CD73. Blocking CD73, or the adenosine signal it produces, reduced tumor cell numbers, scar-tissue cell activity, collagen buildup, and immune-suppressing cell features in their experiments.
- **Why it matters**: Cholangiocarcinoma has few effective treatments, and the paper suggests the CD73-adenosine-A2B pathway as a possible drug target for loosening the tumor's supportive surroundings. The text does not report clinical testing, so its relevance to patients is still unknown.
- **Background needed**: - KRAS: a gene that, when mutated, can keep cells signaling to grow; common in many cancers.
- Cholangiocarcinoma: cancer of the bile ducts; the intrahepatic form arises inside the liver.
- Desmoplasia: dense fibrous scar-like tissue that builds up around some tumors.
- Tumor microenvironment: the non-cancer cells (fibroblasts, immune cells) and materials surrounding a tumor that can help or hinder it.
- CD73: an enzyme on cell surfaces that converts molecules into adenosine, a signaling molecule that can dampen immune responses.
- A2B receptor: a receptor on cells that adenosine binds to; blocking it is one way to interrupt the signal.
- Murine model: a genetically engineered mouse used to study human disease; results may not carry over directly to people. · level: research-level

<details><summary>Original abstract</summary>

Background & Aims. Intrahepatic cholangiocarcinoma (iCCA) is an aggressive malignancy characterized by extensive desmoplasia and immune dysfunction, with limited effective therapeutic options. CD73-generated extracellular adenosine is a key regulator of tumor-promoting stromal and immune states, yet whether oncogenic KRAS engages this pathway to remodel the iCCA tumor microenvironment remains unknown. Approach & Results. We developed a lineage-restricted, inducible KrasG12V murine model of cholangiocyte-derived iCCA and integrated in vivo pharmacologic intervention and histopathologic analysis with in vitro transcriptomic, metabolomic, fibroblast, and macrophage analyses to define KRAS-driven tumor microenvironment interactions. Graded KrasG12V activation produced progressively aggressive iCCA with reduced survival, pERKT202/T185 activation, expansion of SOX9+ malignant cells, and marked upregulation of CD73, while RAS inhibition reduced NT5E expression, which encodes CD73, and ADORA2B, which encodes the A2B adenosine receptor. CD73 inhibition reduced SOX9-positive tumor cells, fibroblast activation, collagen deposition, and immunosuppressive myeloid features. Conditioned media from CD73-inhibited iCCA cells altered TGF{beta} and extracellular matrix-associated transcriptional programs in fibroblasts. Adenosine supplementation restored FAP and TGF{beta}1 expression, whereas A2B receptor blockade suppressed these responses, along with metabolomic evidence of reduced extracellular adenosine in the secretome of the iCCA cells following CD73 inhibition. Conclusions. These findings establish a graded KrasG12V model of cholangiocyte-derived iCCA and identify CD73-derived adenosine as a mediator of oncogenic KRAS-associated stromal and immune remodeling, highlighting the CD73-adenosine-A2B axis as a potential therapeutic target for disrupting the tumor-supportive microenvironment.

</details>

## Ecology and evolution

### [Incorporating structural information into models of protein evolution](https://www.biorxiv.org/content/10.64898/2026.12.08.772403v1)
*Seo, T.-K.; Thorne, J. L.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.08.772403 v1 · relevance 0.09

- **In one sentence**: The paper proposes a 400-state continuous-time Markov model that jointly tracks amino acid identity and a structural state at each protein site, and relates it to existing 20-state amino acid and 20-state structural models.
- **In plain words**: Evolutionary biologists use mathematical models to describe how protein sequences change over time, which helps them reconstruct family trees of species. This paper combines two existing views of proteins, the sequence of amino acids and the three-dimensional structural environment at each position, into one larger model. The authors show, through theory and analysis of real data, how the older sequence-only models and the newer structure-only models can be understood as pieces of this combined framework.
- **Why it matters**: Better models of protein change can improve phylogenetic inference, the work of estimating evolutionary relationships from sequence data. The text does not report specific performance gains, so the practical payoff is not established from this description alone.
- **Background needed**: - Phylogenetics: estimating evolutionary family trees from molecular data.
- Continuous-time Markov process: a model where a site switches between states at random rates over time; the rates are collected in a rate matrix.
- Amino acids: the 20 building blocks of proteins; a sequence position can hold any of them.
- Protein tertiary structure: the 3D folded shape of a protein; structural states describe local environment at each position (20 such states in the models referenced).
- Combining two 20-state variables gives 20 x 20 = 400 possible joint states per site.
- Empirical data analysis: testing models against real protein alignments. · level: research-level

<details><summary>Original abstract</summary>

Probabilistic models of molecular sequence change have long played important roles in phylogenetic analysis. Recently, probabilistic models that incorporate information from protein tertiary structure but that do not directly represent amino acid sequence data have shown promise for phylogenetic inference. Here, we suggest new models of protein change in which structural information is combined with amino acid sequence information. By combining 20 amino acid states and 20 structural states, we represent each position in a protein sequence with one of 400 ($20^2$) possible character states and model the changes between these 400 states via a continuous-time Markov process. Through theoretical investigation and empirical data analysis, we show how conventional 20-state amino acid models and recently proposed 20 state structural models can be related within a 400-state framework.

</details>

### [Phylogenies capture functional diversity when branch lengths measure phenotypic change](https://www.biorxiv.org/content/10.64898/2026.12.08.772359v1)
*Maitner, B. S.; Pearse, W. D.; Roehrdanz, P. R. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.08.772359 v1 · relevance 0.09

- **In one sentence**: The paper argues that phylogenetic trees rescaled so branch lengths reflect inferred phenotypic change, rather than elapsed time, capture functional diversity better than dated trees and can change conservation priorities.
- **In plain words**: Researchers use family trees of species to guess how different species are in traits they have not measured, which matters when deciding which species to protect. This paper asks whether the lengths of the branches in those trees should measure time or the amount of change in traits, and it reports that trees scaled to trait change did a better job of reflecting functional differences between species. The abstract says this holds across the varying rates of change seen in real groups of species, and that it can shift which species look most worth conserving.
- **Why it matters**: It bears on a long-running dispute over whether phylogenetic diversity, a common conservation measure, can stand in for traits that are missing for many species. The claim that the problem lies in how branch lengths are scaled, not in the tree's shared ancestry, is worth checking, though the summary alone does not show how broadly it holds.
- **Background needed**: - Phylogeny: a branching diagram showing how species are related through shared ancestors.
- Topology: the branching pattern itself, without regard to lengths.
- Branch length: the length of a line in the tree; usually set to elapsed time (a "dated" tree) but here set to amount of trait change.
- Phylogenetic diversity: a conservation measure summing the branch lengths that link a set of species, used to rank what to protect.
- Functional diversity: how much species differ in traits that affect how they live and what they do.
- Rate variation: traits and lineages change at different speeds, so time is an imperfect stand-in for difference. · level: research-level

<details><summary>Original abstract</summary>

Phylogenies are central to modern conservation biology, yet whether a phylogeny can stand in for unmeasured traits has been argued, without resolution, since phylogenetic diversity was proposed as a conservation currency. That debate has analysed phylogenetic data from the perspective of its topology (shared ancestry), largely disregarding branch lengths, which encode how much difference that ancestry implies. Time is a poor currency for phenotypic difference, because distance is not linear in time even at constant rates. Rates also vary among traits and branches. Measuring branches in inferred phenotypic change leaves the topology untouched, so any difference in performance belongs to the units alone. Here, we show that the shortcoming long attributed to phylogeny belongs to its branch lengths: rescaled trees describe functional difference better than dated trees throughout the rate variation real clades show, better than the measured traits themselves wherever trait coverage is sparse, and they change which species conservation would prioritize.

</details>

## Plant biology

### [Lead (Pb) exposure causes root epidermal-specific twisting associated with microtubule orientation](https://www.biorxiv.org/content/10.64898/2026.12.08.772382v1)
*Zheku, J.; Mello, S.; Hazelwood, O. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.08.772382 v1 · relevance 0.06

- **In one sentence**: In Arabidopsis thaliana and maize, lead (Pb) exposure makes roots twist right-handed in an epidermis-specific way, with microtubule and cellulose microfibril orientation in the epidermis shown to be angled.
- **In plain words**: Plant roots grow through soil that can contain toxic metals such as lead. This study reports that when lead is present, the roots of a model plant (Arabidopsis) and a crop (maize) coil in a right-handed twist, and that the twisting comes from the outer skin layer of the root rather than the inner tissues. The authors link this to the angled arrangement of internal fibres in the skin cells.
- **Why it matters**: Root twisting is a visible change in growth under a common soil pollutant, so it could help researchers study how plants sense and respond to toxic metals. The text does not show whether the twisting helps the plant survive lead, so its adaptive value is still a claim to be tested.
- **Background needed**: - Roots anchor plants and absorb water and minerals from soil.
- Lead is a toxic heavy metal that can enter soil from pollution.
- Epidermis: the outermost cell layer of a root, in contact with soil.
- Microtubules: thin protein fibres inside cells that guide the direction of cell growth.
- Cellulose microfibrils: strong fibres in plant cell walls; their orientation shapes how cells expand.
- Right-handed twisting: a helical coiling of the root, like a right-handed screw, viewed along the root.
- Arabidopsis thaliana: a small flowering plant widely used as a lab model; Zea mays is maize. · level: intermediate

<details><summary>Original abstract</summary>

Plants are continuously exposed to changing environments, which must be interpreted and integrated into plant responses. Plant roots, which function to absorb water and nutrients from the soil, are also exposed to toxic metals along with essential minerals. To date, the roots adaptive response to toxic metal has not been reported, although the roots are exposed to distinct toxic metals for a wide range of concentrations throughout plant evolution. In this study, we demonstrated that the model plant Arabidopsis thaliana and the crop plant Zea mays roots twist towards the right-handed direction in presence of toxic metal, lead (Pb), as an adaptive response. The right-handed root twisting is a cell-type specific response of root epidermal, not inner, layers in both species. Furthermore, the microtubule, as well as cellulose microfibril, orientation in the epidermis of Arabidopsis thaliana is angular. This study highlights the multi-scale (cytoskeleton to cell to tissue) twisting as an adaptive response to Pb.

</details>

### [MiniBiosphere: Design and Validation of Laboratory Scale Platform for Controlled Environment Plant Research](https://www.biorxiv.org/content/10.64898/2026.12.09.772504v1)
*Konert, G.; Nabuti, J.; Pyytovaara, S. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772504 v1 · relevance 0.05

- **In one sentence**: MiniBiosphere is a modular, laboratory-scale platform with programmable multi-spectrum lighting, per-pot irrigation, automated imaging, sealed-chamber CO2 exchange measurement and centralized data logging, tested in a lettuce experiment with stepped light levels.
- **In plain words**: Growing plants in controlled indoor spaces, such as vertical farms or grow rooms, requires knowing both how plants respond and what the equipment costs in energy and resources. This paper describes a small, self-contained test chamber built to measure both at once. The authors ran a lettuce test in which the light level was stepped through 30%, 40%, 60%, 80% and back to 40%, and the chamber's measurements tracked the plant's carbon dioxide uptake rising and falling with the light.
- **Why it matters**: Controlled-environment farming depends on balancing plant growth against energy use, and small platforms like this let researchers test ideas before scaling up. The text reports that the system worked together as designed, but it is a validation study with a single crop and a single experiment, so it shows the platform is usable rather than proving any new plant finding.
- **Background needed**: - Controlled environment agriculture (CEA): growing crops indoors under managed light, water, temperature and air.
- Lamp duty: the percentage of time or power a lamp runs at, used to set light intensity.
- Photon flux density: how many light particles hit a surface each second, a measure of usable light.
- Far-red and UV-B: parts of the light spectrum outside what human eyes see; plants respond to them differently.
- Net CO2 exchange: the balance between CO2 a plant takes in during photosynthesis and CO2 it releases; measured here by sealing the chamber and tracking CO2 levels.
- Projected leaf area: the area of leaves seen from above, estimated from camera images without harming the plant.
- Validation study: a test showing that a tool or system works as intended, rather than a discovery about plants. · level: intermediate

<details><summary>Original abstract</summary>

Controlled environment agriculture (CEA) requires experimental approaches that connect plant physiological responses with environmental treatments and the technical resources required to generate them. Such integration is important for translating fundamental plant research into the development of more efficient cultivation technologies. Here, we present MiniBiosphere, a modular laboratory scale research platform designed to investigate interactions between equipment operation, environmental conditions, and plant responses. The system combines eight independently programmable illumination spectral types ranging from UV-B to far-red, individual pot irrigation, alternative automated imaging configurations, chamber level CO2 exchange measurements, and centralized experimental control and data acquisition. The platform was evaluated with a lettuce (Lactuca sativa L.) experiment using sequential lamp duties of 30%, 40%, 60%, 80%, and 40%. Automated plant imaging enabled non-destructive monitoring of projected leaf area, while environmental measurements documented actual cultivation conditions relative to programmed setpoints. Sealed-chamber CO2 measurements demonstrated the ability to detect changes in net chamber CO2 exchange, with uptake increasing across the increasing illumination settings and decreasing following the return to 40% lamp duty. Additional measurements characterized substrate-containing background CO2 exchange and physical chamber leakage, supporting the interpretation of the physiological measurements. The illumination system was independently characterized through direct electrical power and photon flux density measurements, complemented by an empirical model for estimating power consumption under different spectral channel combinations. Together, these results demonstrate the coordinated operation of MiniBiosphere's principal experimental functions and provide a basis for investigating plant responses alongside the actual environmental conditions and technical requirements of their treatments. The modular architecture supports laboratory research connecting fundamental plant physiology with the development and evaluation of more resource efficient CEA strategies.

</details>

## Bioengineering and synthetic biology

### [Calcium-activated protein secretion for controlled delivery with synthetic cells](https://www.biorxiv.org/content/10.64898/2026.12.10.773038v1)
*Chen, S. J.; Parvizian, P.; Huang, A. J. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.10.773038 v1 · relevance 0.06

- **In one sentence**: A synthetic-cell system in which calcium activates calpain-1 protease to cut protein or peptide cargo off a lipid membrane tether, freeing a penetratin tag to carry the cargo across the membrane, demonstrated on SUPER templates and giant synthetic cells.
- **In plain words**: Researchers built a man-made cell-like container that can release a drug-like protein on command. The release is triggered by calcium, a signal that living cells use to send messages, and an enzyme that cuts the protein loose from the membrane. The team showed this cutting and release working in lab test setups and in synthetic cells, including release of a tagged protein and a small peptide to the outside.
- **Why it matters**: The work offers a way to connect different sensing inputs to a release step, which is a central design problem for stimuli-responsive drug delivery in synthetic cells. Whether it leads to practical therapeutics is not shown in the text, which only describes proof-of-concept demonstrations.
- **Background needed**: - Synthetic cells: non-living, cell-like compartments built from lipid membranes, used to study or mimic cell behavior.
- Calcium as a second messenger: a signal ion that living cells use to pass on messages after an initial trigger.
- Protease (calpain-1): an enzyme that cuts proteins at specific sites; here, calcium switches it on.
- Lipid bilayer: the double-layer fatty membrane that forms the boundary of a cell or synthetic cell.
- Membrane tether (His6-Ni-NTA, SNAP-tag): molecular handles that hold cargo to the membrane until cut free.
- Penetratin: a short cell-penetrating peptide that helps molecules cross membranes.
- Calcium ionophore: a molecule that carries calcium ions across a membrane, used here to let calcium in.
- SUPER templates: supported lipid bilayers with extra membrane reservoir, used as a flat test surface.
- mCherry, HiBiT: a red fluorescent protein used as a visible marker, and a small peptide tag used for detection. · level: research-level

<details><summary>Original abstract</summary>

Synthetic cells are nonliving structures that mimic biological cells and hold promise for stimuli-responsive drug delivery. A key design challenge is coupling different sensing systems to a robust release mechanism. Here, we introduce calcium-activated protein secretion (CAPS), a system that releases purified, preloaded protein and peptide cargo from synthetic cells via a calcium-activated protease. Inspired by calcium's role as a second messenger in living cells, we chose it as a trigger to link upstream sensing modules, such as gated ion channels or pores, to cargo release. Cargo fused to the cell-penetrating peptide penetratin is tethered to lipid membranes through His6-Ni-NTA or SNAP-tag-benzylguanine interactions. Calcium activates calpain-1, which cleaves the cargo from its membrane tether, allowing penetratin to mediate its passage across the synthetic cell membrane. We demonstrate calpain-mediated cleavage using supported lipid bilayers with excess membrane reservoir (SUPER) templates. In synthetic cells, calcium influx mediated by a calcium ionophore triggered redistribution of CAPS-mCherry from the membrane to the lumen. We further demonstrate extracellular release of a mCherry-FLAG-tag protein and HiBiT peptide. This platform provides a useful tool for future integration with sensing systems to develop synthetic cells for programmable, stimuli-responsive therapeutics.

</details>

### [RNA Hexamer Motifs Promote RNA-Binding Protein-Mediated Nuclear Shuttling of Oligonucleotide Therapeutics](https://www.biorxiv.org/content/10.64898/2026.12.09.772657v1)
*Chang, R.; Li, Y.; Fang, Y. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.09.772657 v1 · relevance 0.05

- **In one sentence**: The paper reports short RNA hexamer motifs that recruit endogenous nucleocytoplasmic shuttling RBPs (notably hnRNPA1 and hnRNPA2B1) to raise nuclear accumulation of antisense oligonucleotides and siRNAs, with a bottlebrush polymer delivery platform boosting exon 53 skipping in a Duchenne mouse model.
- **In plain words**: Many drugs made of short genetic sequences need to reach the cell's nucleus to act on RNA there, but they often get stuck in the cell body. This work attaches a short RNA "address tag" that grabs natural proteins which carry RNA in and out of the nucleus, so the drug accumulates there. In mice with a muscle disease model, adding the tag and a delivery carrier roughly tripled a targeted gene-correction effect in muscle, per the authors.
- **Why it matters**: Nuclear delivery is a recognized bottleneck for oligonucleotide drugs, so a sequence-based targeting tag that works through natural transport proteins could be a modular addition to other designs. The text reports limited changes in gene expression and splicing, but the safety and generality of the approach beyond these models are not established here.
- **Background needed**: - Oligonucleotide therapeutics: short synthetic DNA/RNA-like strands that bind a target RNA to block or change it (e.g., antisense oligonucleotides, siRNAs).
- Nucleus vs. cytoplasm: the cell's inner compartment (nucleus) holds the genetic material and where RNA is processed (splicing); many drugs act in the outer compartment (cytoplasm).
- RNA-binding proteins (RBPs): proteins that attach to specific RNA sequences and control where RNA goes and how it is processed; hnRNPA1 and hnRNPA2B1 are examples that shuttle between nucleus and cytoplasm.
- Hexamer motif: a six-letter RNA sequence pattern that serves as a binding signal.
- Exon skipping: editing a gene's splicing so an exon is left out, used in Duchenne muscular dystrophy to restore a shortened but functional dystrophin protein.
- Bottlebrush polymer: a branched polymer carrier used here to help deliver the drug. · level: research-level

<details><summary>Original abstract</summary>

Efficient nuclear delivery remains a key challenge for oligonucleotide therapeutics targeting nuclear RNA. Inspired by naturally occurring RNA localization mechanisms, we developed RNA hexamer motifs that recruit endogenous nucleocytoplasmic shuttling RNA-binding proteins (RBPs) to promote nuclear accumulation. Using hnRNPA1 as a model RBP, we identified a high-affinity RNA hexamer, R1, and generated chemically optimized derivatives. RBP profiling and functional perturbation studies implicated hnRNPA1 and hnRNPA2B1 in R1-mediated nuclear accumulation, while transcriptome-wide analyses revealed limited perturbations in gene expression and alternative splicing. Motif incorporation enhanced antisense oligonucleotide- and small interfering RNA-mediated modulation of nuclear RNA targets in vitro and in vivo. Integration of R1 with a bottlebrush polymer-assisted delivery platform increased exon 53 skipping approximately threefold across muscle tissues in a mouse model of Duchenne muscular dystrophy relative to the corresponding R1-free formulation. These findings establish RNA-based nuclear targeting as a modular delivery strategy, extending the sequence programmability of oligonucleotide therapeutics from molecular target recognition to subcellular localization.

</details>

## Mathematical biology (arXiv)

### [Unraveling the fractional SIS epidemic process](https://arxiv.org/abs/2612.18652)
*Brian L. Chang, Matteo D'Alessandro, Piet Van Mieghem* · `q-bio.PE` · arXiv:2612.18652v1 · relevance 0.10

- **In one sentence**: The paper studies what the fractional-order extension of continuous-time Markov processes physically means, using the simple SIS epidemic model on small graphs with time-varying infection rates.
- **In plain words**: The paper looks at a mathematical way of generalizing random, step-by-step processes, such as how a disease spreads through a population, by adding a fractional order that changes how memory of the past is treated. The authors test this on a simple model of an infection that spreads and recovers (SIS) on small networks. They report partial insight into the underlying mechanisms but say a complete understanding has not been reached yet.
- **Why it matters**: Fractional extensions are mathematically neat, but their real-world meaning has been unclear, so any clue about what they describe is of interest. The authors suggest that results with time-varying infection rates, which occur in real epidemics, point toward a physically sensible interpretation, but the text does not show how strong or general that evidence is.
- **Background needed**: - Markov process: a random process where the next state depends only on the current state, with rates governing transitions.
- SIS model: a simple epidemic model where individuals are either susceptible or infected and can become reinfected after recovering.
- Fractional calculus: a generalization of derivatives and integrals to non-integer orders; the order alpha tunes the extension.
- Mittag-Leffler function: a generalized exponential-type function that replaces the ordinary exponential in fractional solutions.
- Small graphs: networks with few nodes, used here as a tractable test case. · level: research-level

<details><summary>Original abstract</summary>

Fractional calculus allows us to extend any continuous-time Markov process to a broader class in the fractional order $\alpha$, with a highly attractive exact solution, where the exponential eigenfunctions are replaced by Mittag-Leffler eigenfunctions. The mathematical elegance raises the question of the physical meaning of the $\alpha$-fractional extension. While confining to simple SIS epidemics on small graphs, we unravel here some of its underlying mechanisms. Although a complete and precise understanding is not yet achieved, our results on time-varying epidemic rates (that occur in real epidemics over its entire course) seem to point towards a physically correct interpretation of the $\alpha$-fractional extension of Markov processes.

</details>

### [Inferring cell-cell signaling interaction by integrating spatiotemporal dynamics of gene expression and cell morphology](https://arxiv.org/abs/2612.18157)
*Yixuan Chen, Hongli Wang, Guoye Guan* · `q-bio.QM` · arXiv:2612.18157v1 · relevance 0.09

- **In one sentence**: A data-driven framework combining single-cell gene expression, spatial proximity, and 3D cell morphology infers which cells send Wnt signals to which neighbors during C. elegans embryo development, yielding 126 candidate signaling pairs.
- **In plain words**: Cells in a developing embryo talk to each other by releasing chemical messages that bind to receptors on nearby cells, but it is hard to tell which cell is sending a signal to which. This paper builds a computational method that combines gene activity data, how close cells sit to each other in 3D, and their shapes to guess these sender-receiver pairs, using the Wnt signaling pathway in a roundworm embryo as the test case.
- **Why it matters**: Mapping who signals whom during development is central to understanding how tissues form, and the authors suggest the predicted pairs can be tested experimentally. The text reports predictions and supporting evidence from reporter and transcriptomic data but does not show experimental confirmation of the predicted signal sources, so the results should be treated as candidate hypotheses for now.
- **Background needed**: - Cell signaling: a signal molecule (ligand) binds a receptor on another cell and triggers a response.
- Wnt signaling: a conserved pathway that guides cell fate and body patterning in animals.
- C. elegans: a tiny roundworm whose embryo's cell lineage is mapped cell by cell, making it a common model organism.
- Single-cell transcriptomics: measuring which genes are active in individual cells.
- Fluorescent reporters: genes tagged with glowing markers to show where and when they are active.
- Lineage tracing: following which cells descend from which earlier cell.
- Apoptosis: programmed cell death; engulfment means one cell absorbs a dying neighbor. · level: research-level

<details><summary>Original abstract</summary>

Intercellular signal transduction, where ligands bind to receptors to trigger cellular responses, is a crucial regulatory mechanism for a wide range of physiological processes. However, constrained by the molecular complexity and technological difficulties, it remains challenging to systematically resolve ligand-receptor cell pairs and link them to downstream physiological events. Here, we developed a data-driven computational framework integrating single-cell gene expression profiles, spatial constraints, and three-dimensional cell morphology to systematically infer cell-cell signaling events. Illustrated with Wnt signaling during Caenorhabditis elegans embryogenesis, 126 putative signaling pairs involving 29 candidate receptor cells are identified. Fluorescent reporter profiles covering 412 genes and a single-cell transcriptomic dataset covering over 20,000 genes provide complementary evidence of daughter-cell expression divergence. Candidate signaling pairs were associated with several developmental processes, including bilateral symmetry among embryonic progenitors of larval Wnt-responsive cells, apoptotic fate divergence with putative engulfment by sister or cousin cells, and successive signaling events during coelomocyte specification. By integrating molecular profiling, lineage tracing, and spatial morphodynamics, this framework not only provides testable targets for the experimental verification of signal sources, but also offers an extensive approach for systematically inferring signaling networks in other multicellular systems.

</details>

## Epidemiology

### [Vascular risk, small vessel disease and cognition: ethnoracial profiles in 14 cohorts](https://www.medrxiv.org/content/10.64898/2026.12.10.26369811v1)
*Husein, N. K.; Ho, M. P.; Lin, K. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.10.26369811 v1 · relevance 0.13

- **In one sentence**: Cross-sectional individual-participant analysis of 12,752 adults from 14 cohorts linking vascular risk factors to MRI markers of cerebral small vessel disease, cognition, and how these patterns vary across ethnoracial groups.
- **In plain words**: Small blood vessels in the brain can get damaged over time, and this is linked to memory loss, stroke and dementia. The researchers pooled data from 14 studies covering more than 12,000 adults to see which everyday health factors, such as high blood pressure and diabetes, go with which kinds of brain-vessel damage on scans, and how that relates to thinking skills.
- **Why it matters**: The paper suggests that different vascular risk factors track with different brain scan markers, and that the pattern looks broadly similar across ethnoracial groups. Because the design is cross-sectional (a single snapshot in time), it shows associations rather than cause and effect, and the authors note that ethnoracial group was largely tied to cohort, which limits conclusions about group differences.</why>
<parameter name="background">- Cerebral small vessel disease: damage to the tiny blood vessels deep in the brain, seen on MRI as white matter hyperintensities (bright spots in white matter), lacunes (small fluid-filled holes), and enlarged perivascular spaces.
- Vascular risk factors: conditions and habits such as high blood pressure, diabetes, body mass index, smoking, and alcohol use.
- APOE ε4: a common gene variant linked to Alzheimer's risk.
- Individual-participant data pooling with random-effects meta-analysis: combining raw data from several studies while allowing for differences between them.
- Standard deviation (SD) units: effect sizes expressed relative to the spread of scores, so 0.2 SD is a small effect.
- False discovery rate correction: an adjustment for running many statistical tests at once.
- Intracranial volume: a measure of head size, used to check whether group differences are just head-size effects.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

INTRODUCTION: Cerebral small vessel disease (CSVD) contributes to dementia, stroke and cognitive decline. Whether vascular risk factors relate similarly to each CSVD neuroimaging marker, which markers relate to cognition, and whether these profiles differ across ethnoracial groups is under-explored. METHODS: Cross-sectional individual-participant-data analysis of 12,752 adults from 14 international cohorts. Within each cohort, white matter hyperintensities (WMH), perivascular spaces (PVS), lacunes and brain volumes were regressed on hypertension, diabetes, body mass index, smoking, alcohol, APOE {varepsilon}4 and education, and cognition on these MRI measures. Estimates were pooled by random-effects meta-analysis with false discovery rate correction. Cohort-, age- and sex-adjusted group profiles were compared without and with intracranial-volume adjustment. RESULTS: Hypertension ({beta}, 0.222 SD; 95% CI, 0.119-0.325) and diabetes ({beta}, 0.182 SD; 95% CI, 0.091-0.273) were associated with greater whole-brain WMH (7 cohorts each), as was each 10 mm Hg higher systolic or diastolic pressure (linear models). Diabetes was associated with lacune presence and count and, in secondary blood-pressure analyses, diastolic pressure with PVS counts. Greater WMH was related to lower processing speed, memory and global cognition, and more lacunes to lower global cognition and memory. Hypertension-WMH and diabetes-WMH associations were present within each main ethnoracial group and varied little by ethnoracial group or sex. Groups with more vascular risk did not have greater WMH. DISCUSSION: Vascular risk factors showed cross-sectional, marker-specific associations with CSVD. Ethnoracial differences in WMH partly attenuated with head-size adjustment, and ethnoracial group was largely confounded with cohort; WMH was available in 7 cohorts. Clinically, neuroimaging complements, but does not replace, vascular-risk assessment.

</details>

### [Estimating human-animal contact patterns relevant to zoonotic disease transmission in the general population](https://www.medrxiv.org/content/10.64898/2026.12.11.26370203v1)
*Gonzalez, J.; Debin, M.; Dommergues, L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370203 v1 · relevance 0.04

- **In one sentence**: A nationwide French online survey of 7,815 people in 2025 quantifies how often members of the general population contact animals, and how those contacts vary by occupation, age and animal type, to produce contact matrices for zoonotic transmission risk.
- **In plain words**: Diseases that jump between animals and people, such as some flu strains or other zoonoses, depend partly on how often people actually touch animals. Until now most studies of this looked only at high-risk groups, such as farm or clinic workers, so the everyday risk for the wider public was poorly measured. The authors asked nearly 8,000 people in France about their animal contacts and used statistical models to estimate how many contacts occur and what drives them.
- **Why it matters**: Contact data for the general population gives a baseline for judging how zoonotic pathogens could spread beyond high-risk workers. The text does not report any specific outbreak or disease link, so its direct relevance to particular threats is not shown here.
- **Background needed**: Zoonotic pathogen: a microbe that passes between animals and humans. Human-animal contact: any touching or close interaction with animals, here counted per day. Survey-based regression model: a statistical method that estimates how factors such as age, job or setting relate to the number of contacts. Contact matrix: a table showing how often people in one group have contact with animals in another group, used in disease modelling. Median: the middle value of a set of numbers, used here to summarise typical contact counts. Results are from a single country in one year. · level: intermediate

<details><summary>Original abstract</summary>

Accurately evaluating zoonotic pathogen transmission requires formally quantifying human-animal contacts. Current studies focus on high-risk groups and lack quantitative information, hindering assessment of zoonotic transmission risk for the general population. Here, we collected data on human-animal contacts nationwide in France in 2025 using online surveys, fitted a series of statistical regression models to estimate the number and determinants of human-animal contacts, and produced relevant contact matrices. Out of 7,815 participants, 68.3% reported have contact on a given day. Most contacts occurred with pets (87.1%), although contacts with a diversity of farm animals were also reported. Animal touching occurred mainly at home with pets, similarly for all age groups, while an increased number of contacts occurred in occupational settings, particularly for those working in the animal health, conservation, training and breeding sectors. Contacts were 1.7 and 3.9 times higher in the occupational group compared with the non-occupational group, for cats and dogs respectively, with the non-occupational group touching one animal or less on a given day. Regarding farm animals, the number of contacts peaked for adults working with domestic ruminants (median range 5.5-22.2), whilst most non-occupational contacts concerned poultry. We illustrate that large-scale data collection on human-animal contacts from the general population can improve zoonotic transmission risk assessment, and provides a benchmark to investigate further specific subgroups or socio-cultural settings.

</details>

## Infectious diseases

### [Gut profiles of asymptomatic Salmonella carriers suggest that microbiota composition may prevent disease](https://www.medrxiv.org/content/10.64898/2026.12.10.26370143v1)
*Chen, C.; Herzog, M.; Nguyen, B. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.10.26370143 v1 · relevance 0.04

- **In one sentence**: Small case-control study comparing gut microbiota (16S rRNA amplicon profiling with predicted functions) and Salmonella isolate virulence (genomics and mouse infection) between symptomatic patients, asymptomatic carriers, donors and healthy controls.
- **In plain words**: Most people who swallow Salmonella bacteria get food poisoning, but a small minority carry it with no illness. This study asked whether the bacteria themselves or the community of gut microbes in the person explain the difference. The researchers found the Salmonella strains from sick and healthy carriers behaved similarly in mice, and that sick people had fewer of certain gut bacteria families.
- **Why it matters**: It suggests that the wider gut microbial community, rather than the strain's virulence, may influence whether an infection causes disease, which could point toward protective strategies. The sample is very small (9 symptomatic patients, 23 carriers) and the study is correlational, so any protective role for these bacteria is unproven and the text itself calls for further work.
- **Background needed**: - Salmonella is a bacterium that commonly causes gastroenteritis (stomach and intestine inflammation).
- Asymptomatic carriers harbor the bacteria without getting sick; the text says under 1% of the general population is colonized this way.
- The gut microbiota is the community of microbes living in the intestine.
- 16S rRNA sequencing identifies bacteria by a marker gene, showing which families are present and in what proportions; "predicted functions" are inferred from that, not directly measured.
- Alpha diversity is a measure of how many different kinds of microbes are in one sample.
- Enterotypes are broad, recurring community patterns in gut microbiota.
- Fecal microbiota transplant (FMT) is transferring stool from a donor to a recipient to reshape their gut microbes.
- Lachnospiraceae and Ruminococcaceae are bacterial families often linked to gut health. · level: intermediate

<details><summary>Original abstract</summary>

Background: While most persons exposed to Salmonella develop gastroenteritis, less than 1% of the general population is asymptomatically colonized. To identify mechanisms protecting against symptomatic infection, we characterized the gut microbiota of asymptomatic Salmonella carriers, symptomatic patients and healthy controls. Methods: Fecal samples were collected from 9 symptomatic Salmonella patients, 23 asymptomatic carriers, 11 fecal microbiota transplant donors and 9 healthy individuals. Isolate virulence was assessed by genome analysis and mouse infection, and the microbiota was profiled by 16S rRNA amplicon sequencing with inferred functions. Results: No genomic feature of Salmonella isolates was associated with symptomatic infection. Mice infected with S. Typhimurium or Enteritidis strains from symptomatic and asymptomatic individuals showed comparable colonization and pathology. Symptomatic and asymptomatic carriers showed similar but markedly reduced alpha diversity compared to donors and healthy individuals. Multivariate analysis distinguished all groups except donors from healthy individuals, although significantly heterogeneous group dispersions may contribute to these differences. Symptomatic profiles showed reduced prevalence of Lachnospiraceae and Ruminococcaceae, and of predicted degradation and biosynthesis functions. Community profiling identified three enterotypes resembling eubiotic-like, dysbiotic-like and intermediary profiles, with the dysbiotic profile similarly depleted in these families. Discussion: The comparable virulence of symptomatic and asymptomatic isolates suggests that strain virulence does not determine whether the host develops disease. Symptomatic patients instead lacked Lachnospiraceae and Ruminococcaceae, families reported to be positively associated with gut health, while several beneficial species were enriched in non-symptomatic profiles. Future studies should investigate the protective potential of these taxa.

</details>

### [Leveraging Electronic Health Data to Map West Nile Neuroinvasive Disease Risk in Maryland and Washington DC](https://www.medrxiv.org/content/10.64898/2026.12.09.26369998v1)
*Judson, S.; Stephan, N.; Biche, P. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.09.26369998 v1 · relevance 0.03

- **In one sentence**: This paper uses granular electronic health record data and fine-scale environmental covariates in an ecological niche model to map West Nile neuroinvasive disease risk at 1 km² resolution in Maryland and Washington, DC, and compares three methods for correcting healthcare surveillance bias.
- **In plain words**: West Nile virus, spread by mosquitoes, can cause a serious nervous-system illness. This study uses detailed patient records from hospitals and clinics, together with local environmental data, to estimate which small neighborhood-sized areas in Maryland and Washington, DC face higher risk of that illness. The authors also tested three ways of correcting for the fact that people who get tested or seen by doctors are not a random sample of everyone.
- **Why it matters**: Maps at this scale could help local health departments decide where to focus mosquito control or prevention, which the authors suggest as the use of their findings. The text does not report how well the predictions performed in practice, so the practical value is still unproven from this summary alone.
- **Background needed**: - West Nile virus is spread by mosquitoes, mainly from birds to humans; most infections cause no or mild symptoms.
- West Nile neuroinvasive disease (WNND) is the severe form that affects the brain or nervous system.
- Electronic health record (EHR) data are routine digital medical records from clinical care.
- Surveillance bias: cases are only found where people get tested and diagnosed, so raw case counts can mislead.
- Ecological niche modeling: a statistical method that links places where a disease occurs to environmental conditions to predict where it may occur elsewhere.
- Eco-epidemiological covariates: environmental and ecological factors (such as land cover, water, or temperature) used as predictors.
- 1 km² resolution: the map divides the region into squares about one kilometer on each side. · level: research-level

<details><summary>Original abstract</summary>

West Nile virus (WNV) is a mosquito-transmitted virus that can cause West Nile neuroinvasive disease (WNND), a highly morbid condition. Identifying communities at greatest risk for WNND could support targeted interventions. While spatial predictions for WNND have been created, these are often at coarse spatial resolution and rarely at the level representing the human-animal-environmental interface. Using granular electronic health record (EHR) data, high-resolution eco-epidemiological covariates, and ecological niche modeling, we predict areas at increased risk for WNND in Maryland and Washington, DC at a 1 km2 resolution. We also compare the performance of three methods to adjust for healthcare surveillance bias. Our findings show that high-resolution EHR and eco-epidemiological data predict spatial risk for WNND, which could inform local preventive measures.

</details>

## Public and global health

### [Childhood Dental Caries and Oral Health Behaviors in a Conflict-Affected Setting: A Cross-Sectional Study Among Children Aged 5-7 Years in Damascus, Syria](https://www.medrxiv.org/content/10.64898/2026.12.10.26370194v1)
*Sulaiman, A. R.; Khalil, P. S.; Alrashee, D.* · `public and global health` · medRxiv doi:10.64898/2026.12.10.26370194 v1 · relevance 0.07

- **In one sentence**: A clinic-based cross-sectional study of 150 children aged 5-7 in Damascus finds very high primary-tooth caries, with less frequent toothbrushing and older age linked to higher caries counts, though the design cannot show causation or population prevalence.
- **In plain words**: Tooth decay in young children is a common problem, and this study looked at it in children attending pediatric dental clinics in Damascus, Syria, during a conflict-affected period. Parents filled in a questionnaire about education, brushing, and diet, and dentists examined the children's teeth using World Health Organization criteria. Nearly all the children had decay in their baby teeth, and children who brushed no more than once a day, and older children, tended to have more decayed teeth.
- **Why it matters**: Tooth decay is a widespread child health problem that can affect eating, nutrition, and quality of life, so it matters for health inequalities. The findings point toward caregiver-focused prevention, but because the children were clinic attenders rather than a random sample, they should be read as a local snapshot, not a national estimate.
- **Background needed**: - Dental caries: tooth decay caused by bacteria acting on sugars, creating holes in teeth.
- dmft / DMFT: standard counts of decayed, missing, or filled teeth; lowercase is for baby (primary) teeth, uppercase for adult (permanent) teeth.
- Cross-sectional study: a snapshot of many people at one time; it shows associations, not cause and effect.
- Clinic-based, nonprobability sample: children were recruited from clinics rather than chosen randomly from the population, so results may not represent all children.
- Poisson regression with incidence rate ratio (IRR): a statistical method for count data; an IRR of 1.38 means about 38% higher expected decayed-tooth count, after adjusting for other factors.
- Confidence interval (CI): the range of values consistent with the data. · level: intermediate

<details><summary>Original abstract</summary>

Background: Dental caries remains a major public health challenge affecting children worldwide and may contribute to broader health inequalities through its impact on well-being, nutrition, and quality of life. This study examined associations between parental educational attainment, oral health behaviors, dietary habits, and dental caries experience among children aged 5-7 years in Damascus, Syria. Methods: This clinic-based cross-sectional study included 150 children aged 5-7 years recruited from pediatric dental clinics between June 1 and November 1, 2025. Parents completed a structured questionnaire, and children underwent clinical examination using World Health Organization criteria. Primary-dentition caries (dmft) was specified as the primary outcome, whereas permanent-dentition caries (DMFT) was summarized separately. Bivariate analyses and multivariable Poisson regression with robust standard errors were performed. Results: Mean dmft was 3.79 {+/-} 1.89, and 145/150 children (96.7%; 95% confidence interval [CI], 92.4-98.6%) had dmft > 0. Mean DMFT was 0.10 {+/-} 0.36, and 12/150 children (8.0%; 95% CI, 4.6-13.5%) had DMFT > 0. In adjusted analyses (n = 149), toothbrushing no more than once daily (incidence rate ratio [IRR] = 1.38; 95% CI, 1.17-1.64; P < 0.001) and age 7 years versus 5 years (IRR = 1.23; 95% CI, 1.04-1.47; P = 0.018) were associated with higher dmft counts. Conclusions: In this clinic-based sample, childhood dental caries was highly prevalent. Less frequent toothbrushing and older age were independently associated with higher primarydentition caries counts. These findings support early caregiver-focused oral health promotion and preventive strategies targeting young children. Because of the cross-sectional design and nonprobability clinic sampling, the findings should not be interpreted as causal or as population prevalence estimates.

</details>

### [Inequalities Between Families in Survival and Longevity Are Partially Explained by Socioeconomic Position](https://www.medrxiv.org/content/10.64898/2026.12.11.26370208v1)
*Berg, n. v. d.; Dijk, I. K. v.; Rodriguez-Girondo, M. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.11.26370208 v1 · relevance 0.05

- **In one sentence**: A two-generation Dutch register study (N=1,331,995, up to 28 years of follow-up) testing whether family clustering of lifespan and longevity is partly explained by offspring socioeconomic position (income and education), using new family longevity scores.
- **In plain words**: This study looks at why lifespan differs between families and whether money and schooling account for some of that gap. Using population records from the Netherlands covering over 1.3 million people, the researchers measured how long parents and siblings lived and how well those family members did on survival, income and education. They report that income and education explain about 18% of the link between parents' longevity and their children's survival.
- **Why it matters**: Socioeconomic inequality in how long people live is large and runs in families, so separating family biology from social position matters for public health policy. The authors' new scores appear to outperform simpler measures when mortality follow-up is incomplete and family sizes vary, though the abstract alone does not show how broadly that holds. The mediation share of about 18% suggests that social factors explain only part of the pattern.
- **Background needed**: - Longevity: how long a person lives, often judged relative to others of similar age, as opposed to lifespan in general.
- Socioeconomic position (SEP): a person's social standing, measured here by income and educational attainment.
- Register data: records kept by national statistics agencies, covering whole populations rather than survey samples.
- Two-generational design: comparing parents with their adult children and siblings.
- Familial clustering: the tendency of lifespan to resemble within families.
- Survival and Cox frailty models: statistical methods for time-to-death data that allow for unobserved shared family risk.
- Mediation: the share of an association accounted for by an intermediate factor, here income and education.
- Within-family analysis: comparing siblings with each other to reduce confounding from shared background. · level: research-level

<details><summary>Original abstract</summary>

Socioeconomic inequalities in lifespan and longevity are substantial and cluster within multigenerational families. Yet, the intergenerational dynamic between lifespan, longevity and socioeconomic position (SEP) remains poorly understood. Using two-generational population register data from Statistics Netherlands (N=1,331,995), with up to 28 years of mortality follow-up, we investigated associations of familial lifespan and longevity with offspring SEP, survival, and partner outcomes. To move beyond population-level familial correlations, we quantified lifespan and longevity clustering within families, enabling us to examine how these patterns relate to SEP and survival. First, we compared empirical scores with our recently developed Family Longevity Beta Score (FLBS) and Cox Frailty (CF) score. Both scores showed substantially stronger associations with survival in data with incomplete mortality follow-up and variable family sizes than empirical alternatives. In addition, higher parental and sibling lifespan and longevity scores were associated with greater offspring income and educational attainment. Second, higher individual- and family-level SEP was consistently associated with better survival, with income showing stronger associations than education, particularly in within-family analyses. Associations between sibling lifespan clustering and individual survival were substantially attenuated after accounting for income. Offspring income and education jointly mediated approximately 18% of the association between parental familial lifespan and longevity and offspring survival. Finally, higher familial lifespan and longevity scores were associated with better survival and higher SEP among offspring partners. Overall, these findings reveal a multigenerational and socially embedded pattern of survival and socioeconomic advantage, in which SEP contributes to familial lifespan and longevity inequalities that extend beyond biological relatives.

</details>

## Psychiatry and neurology

### [Greater OFF Burden Is Associated with Faster Decline in Balance and Freezing in Parkinsons Disease](https://www.medrxiv.org/content/10.64898/2026.12.11.26370063v1)
*Ledingham, D.; Sathyanarayana, S.; Iredale, R. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370063 v1 · relevance 0.17

- **In one sentence**: In 723 people with sporadic Parkinson's disease, mixed-model analyses found that overall motor score did not detectably accelerate after first OFF periods, whereas greater average and accumulated OFF burden tracked with faster decline in the postural instability and gait difficulty (PIGD) score, driven mainly by balance and freezing.
- **In plain words**: People with Parkinson's disease often have "OFF" periods, when their medication wears off and movement symptoms return. This study asked whether the start of these OFF periods, or how much time people spend in them, goes along with worsening movement over time. The researchers found that overall motor scores did not clearly speed up when OFF periods began, but spending more time in OFF was linked to faster worsening of balance and freezing of gait.</plain>
<parameter name="why">Balance problems and freezing are among the hardest Parkinson's symptoms to treat and a major cause of falls, so a measure linked to their decline could help flag who might need device-aided therapy. The authors suggest trials should record OFF burden, but the study is observational, so it shows an association rather than proof that OFF time causes faster decline.</plain>
<parameter name="background">- Parkinson's disease: a progressive brain disorder caused by loss of dopamine-producing cells, affecting movement.
- "ON" and "OFF" states: periods when medication is working (ON) versus when it has worn off and symptoms return (OFF).
- OFF burden: how much of the time, or how many OFF episodes, a person accumulates; the paper used items 4.3 and 4.4 of the motor exam, which rate OFF-period time and disability.
- Motor examination score (MDS-UPDRS part III): a clinician-rated test of movement; a PIGD subscore captures balance, walking and freezing.
- Slope: the rate of change of a score over time; mixed models are statistical methods for tracking repeated measures in many people.
- Dopamine-transporter binding: a brain-imaging marker of how much dopamine system is lost, used here as a disease-stage measure.
- Device-aided therapy: treatments such as pumps or deep brain stimulation for advanced disease.</plain>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Background: Motor fluctuations develop concurrently with worsening balance and freezing of gait in Parkinson's disease. Objectives: To test whether OFF onset or OFF burden is associated with motor decline. Methods: In 723 participants with sporadic Parkinson's disease from the Parkinson's Precision Medicine Initiative, mixed models tested whether total motor examination and postural instability and gait difficulty (PIGD) slopes changed after first OFF, beyond disease duration. We then tested associations of average and accumulated OFF burden (items 4.3 + 4.4) with PIGD decline, adjusting for disease duration, dopamine-transporter binding and non-motor features. ON and practically defined OFF examinations were analysed separately. Results: First OFF occurred in 452 participants (62.5%). There was no evidence that the total-score slope changed after first OFF (ON +0.30 points/year, p=0.080; OFF +0.10, p=0.51). Each standard deviation of average OFF burden was associated with faster PIGD decline (ON 0.071 points/year, 95% CI 0.033-0.108; OFF 0.095, 0.058-0.133; both p<0.001), unattenuated by non-motor adjustment. In the ON state, early burden preceded later decline, and accumulated burden supported the association. Postural stability and freezing accounted for most of the association. Conclusions: Overall motor decline did not detectably accelerate when OFF periods began. Greater OFF burden was associated with faster decline in balance and freezing, independent of measured markers of disease stage. OFF burden may identify people at risk of mobility decline, including candidates for device-aided therapy. Trials assessing motor progression should measure OFF burden and prespecify its analysis.

</details>

### [Subthalamic Deep Brain Stimulation Modulates Disparity-Driven but not Blur-Driven Vergence in Parkinsons Disease](https://www.medrxiv.org/content/10.64898/2026.12.10.26370184v1)
*Quagraine, I.; Gupta, P.; Nambiar, P. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.10.26370184 v1 · relevance 0.11

- **In one sentence**: In 28 people with Parkinson's disease and bilateral subthalamic deep brain stimulation (STN DBS), stimulation ON versus OFF was compared for binocular (disparity plus blur) and monocular (blur-only) vergence eye movements, with exploratory leave-one-patient-out prediction of DBS effects from baseline measures.
- **In plain words**: Parkinson's disease can affect how the two eyes turn inward to focus on near objects. This study tested whether a implanted brain stimulator (deep brain stimulation, aimed at the subthalamic nucleus) changes that eye-turning, using eye-tracking while participants looked at a target moving toward and away from them. The main finding was that stimulation affected eye movements much more when both eyes were used together than when one eye was covered.
- **Why it matters**: Eye-movement measures are a relatively simple, non-invasive way to probe how deep brain stimulation affects movement and visual control in Parkinson's disease. The paper suggests stimulation mainly changes depth cues from the two eyes (disparity) rather than blur, though the predictive analyses were exploratory and no baseline clinical measure survived correction for multiple comparisons.
- **Background needed**: - Vergence: the coordinated inward (convergence) or outward (divergence) turning of the two eyes to look at near or far objects.
- Near point of convergence: the closest distance at which the eyes can still converge comfortably on a target.
- Disparity: the slight difference between the two eyes' images, used by the brain to judge depth.
- Blur: the fuzziness of an image out of focus, which also gives depth-related cues.
- Parkinson's disease: a neurological condition involving movement problems, often treated with deep brain stimulation, where electrodes in the subthalamic nucleus (a brain region involved in movement control) are switched on or off.
- Gain, latency, and gaze stability: how closely eye movement matches the target, how quickly it starts, and how steady the eyes are afterward.
- Leave-one-patient-out cross-validation: a test where a prediction model is built on all but one person and then checked on the person left out. · level: research-level

<details><summary>Original abstract</summary>

Purpose: We examined whether subthalamic deep brain stimulation (STN DBS) modulates disparity plus blur and blur-only vergence in Parkinsons disease (PD) and whether baseline measures predict DBS responses. Methods: We studied 28 participants with PD and bilateral STN DBS with stimulation ON and OFF. Near point of convergence was measured with a pen target. Video oculography recorded responses to target steps between 30 and 244 cm during binocular (disparity plus blur) and monocular (blur only) viewing. Exploratory predictor analyses adjusted for DBS off outcomes and used leave one patient out cross validation. Results: Under binocular viewing, DBS increased vergence gain, shortened latency, and improved post vergence gaze stability. DBS also improved the pen target near point of convergence. Under monocular viewing, DBS reduced post vergence eye velocity, with no change in gain or latency. Vergence gain was lower for divergence than for convergence across viewing and stimulation conditions. Baseline divergence gain improved prediction of the proportions of combined saccade vergence and wrong direction responses during stimulation, reducing held out mean squared error by 31.4% to 50.6%. No baseline clinical measure was significantly associated with DBS related changes after correction for multiple comparisons. Conclusions: STN DBS had broader effects on binocular vergence than on blur only vergence, suggesting preferential modulation of disparity driven vergence in PD.

</details>

## Oncology

### [Prospective In-silico Simulation of the LATIFY Trial Using Biomedical Knowledge Graph and Real-World Data-Driven AI Modeling](https://www.medrxiv.org/content/10.64898/2026.12.10.26370125v1)
*Perlman, A.; Shoshan Hazan, M.; Neuman, H. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.10.26370125 v1 · relevance 0.05

- **In one sentence**: A prospective, prespecified AI simulation built on real-world patient data and a biomedical knowledge graph predicted before readout that the phase III LATIFY trial (ceralasertib plus durvalumab vs docetaxel in previously treated NSCLC) would not show a significant overall survival or progression-free survival benefit, and the reported results matched that prediction.
- **In plain words**: A company-style trial of a lung cancer drug combination was simulated on a computer before its results were public, using records from real patients who would have qualified. The simulation predicted that the new treatment would not clearly help patients live longer or delay tumor growth, and the trial's later published numbers showed the same: no statistically significant benefit on either measure.
- **Why it matters**: It is a rare test of whether computer simulation of a late-stage cancer trial can forecast the outcome before it is announced, which could inform go/no-go decisions and trial planning. The text reports one prospective case and retrospective checks on 14 earlier trials, so it does not yet show that such predictions reliably generalize.
- **Background needed**: - Phase III trial: a large, final-stage test comparing a new treatment with a standard one.
- Overall survival (OS): how long patients live; progression-free survival (PFS): how long before the disease worsens.
- Hazard ratio: a comparison of event rates over time; below 1 favors the new treatment, and a confidence interval spanning 1 means no clear difference.
- ROC-AUC: a 0–1 score of how well a model separates patients who will or will not have an event; 0.5 is chance.
- F1 score and accuracy: summary measures of how often the model's yes/no calls on trial benefit were right.
- Real-world data: records from routine clinical care, used here to build virtual patient cohorts.
- Knowledge graph: a network of linked biomedical facts used to represent drugs and their biological targets.
- Prospective: the prediction was fixed and recorded before the trial result was known.
- NSCLC: non-small cell lung cancer; PD-(L)1 inhibitors are immunotherapy drugs; docetaxel is a chemotherapy. · level: research-level

<details><summary>Original abstract</summary>

Background. Reliable prediction of phase III oncology trial outcomes remains an unmet need, and prospective validation of in-silico trial simulation is limited. LATIFY evaluated ceralasertib plus durvalumab versus docetaxel in patients with advanced or metastatic NSCLC whose disease had progressed after anti-PD-(L)1 therapy and platinum-based chemotherapy. We prospectively assessed whether a prespecified, real-world data-driven simulation could predict the trial's overall survival (OS) and progression-free survival (PFS) results before public disclosure. Methods. We developed a semi-mechanistic AI simulation model that integrates patient-level clinical histories with biologically informed drug representations to model OS and PFS. The model's patient-level outcome prediction performance was evaluated against a hold-out set of real-world patients. The model's trial level prediction performance was evaluated against past randomized NSCLC studies. The LATIFY trial was then simulated prospectively using the trial's prespecified eligibility criteria and endpoint definitions, before trial readout and without access to interim or unpublished results. Virtual comparator and investigational cohorts were generated to estimate survival curves, hazard ratios, 95% confidence intervals, p-values, and median survival. Results. Patient-level predictive performance of survival demonstrated sustained discrimination across follow-up, with time-dependent ROC-AUC values ranging between 0.74 and 0.8 across time bins. At the trial level, simulated and observed outcomes were concordant. Across 16 pairwise comparisons from 14 NSCLC trials, the model predicted statistically significant treatment benefit with an F1 score of 0.86 and accuracy of 0.94 for OS, and an F1 score of 0.82 and accuracy of 0.81 for PFS. The prospective LATIFY simulation was completed before trial readout using a virtual cohort of patients based on RWD patients meeting eligibility criteria. For OS, the simulation predicted no significant treatment effect. The predicted hazard ratio was 0.91 (95% CI, 0.74-1.12; p=0.38), and median OS was 10.7 months for docetaxel and 12.8 months for ceralasertib plus durvalumab. The subsequently reported trial result was closely aligned, with an observed hazard ratio of 0.90 (95% CI, 0.75-1.09; p=0.287) and median OS of 10.0 and 11.1 months, respectively. For PFS, the simulation predicted no significant treatment effect. The predicted hazard ratio was 1.07 (95% CI, 0.85-1.33; p=0.58), and the median PFS was 3.8 months (95% CI, 3.4-4.2) for docetaxel and 4 months (95% CI, 3.6-4.4) for ceralasertib plus durvalumab. The observed PFS similarly showed no significant difference between treatment and control with a hazard ratio of 0.87 (95% CI, 0.73-1.04; p=0.133), and median PFS of 4.1 months in both arms. Both analyses indicated no statistically significant OS or PFS benefit. Conclusions. In a fully prospective setting, the prespecified in-silico simulation correctly predicted that LATIFY would fail to demonstrate statistically significant improvements in either OS or PFS. This prospective prediction of phase III trial failure before public readout highlights the potential of in-silico simulation to strengthen go/no-go decision-making, improve portfolio prioritization, and reduce the clinical, financial, and operational costs of advancing unlikely-to-succeed oncology programs.

</details>

### [Implementation of automated CAR T-cell manufacturing within an ongoing Phase 2 trial of CD19 CAR T: a split-source comparability study](https://www.medrxiv.org/content/10.64898/2026.12.12.26370016v1)
*Danis, S.; Ogen, T.; Keizer, D. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.12.26370016 v1 · relevance 0.03

- **In one sentence**: A split-source comparability study in a Phase 2 CD19 CAR T trial that adapts a manual CAR T manufacturing process to the automated Cocoon bioreactor platform and compares clinical outcomes and hands-on effort with the manual reference method.
- **In plain words**: Some cancer treatments, such as CAR T therapy, are made by taking a patient's own immune cells and engineering them in a lab before returning them. Making these cells by hand is complicated and expensive, so this study tested whether an automated machine could make the same product. The team made parallel batches with the machine and the traditional manual method for 14 patients in an existing clinical trial.
- **Why it matters**: Automating manufacturing could make this kind of therapy cheaper and easier to offer near the patient, which matters for access. The study is small and uncontrolled, though: only four patients received the manual product, so the text does not show that the machine-made product is better, only that it was comparable and needed less hands-on work.
- **Background needed**: - CAR T therapy: a treatment in which a patient's T cells (a type of immune cell) are genetically modified to recognize and attack cancer cells; here the target is CD19, a protein on certain blood cancers.
- Autologous: made from the patient's own cells.
- Point-of-care manufacturing: producing the therapy close to where it is given, rather than in a distant commercial facility.
- Bioreactor: an enclosed vessel that grows cells under controlled conditions; the Cocoon Platform is an automated system of this kind.
- Phase 2 trial: a clinical study testing whether a treatment works in a moderate number of patients, after initial safety testing.
- Cleanroom entries: times staff enter a sterile room, a proxy for labor and contamination risk.
- Complete response: disappearance of detectable cancer signs; partial response means some shrinkage without full disappearance.
- Split-source comparability: the same patient's cells are divided and processed by two methods to compare them directly.
- Note: the abstract reports 10 patients given Cocoon product and 4 given manual product, and gives response rates from a small sample. · level: research-level

<details><summary>Original abstract</summary>

Background. Point-of-care manufacturing of autologous CAR T therapy using automated bioreactor systems is an emerging solution to the challenges of high cost and limited access to commercial CAR T therapies. However, the complexity of manual manufacturing methods and the lack of comparability data between established manual processes and automated bioreactors remain key barriers to wider adoption of point-of-care manufacturing. To address these challenges, a manual manufacturing method for CAR T production was adapted to a scalable automated bioreactor and incorporated into clinical trial production. Results. We adapted an existing manual CAR T manufacturing process to the Cocoon Platform, an automated end-to-end bioreactor, for an established CD19 CAR T product. We enrolled 14 patients with CD19-positive malignancies in an existing phase 2 clinical trial. We manufactured parallel CD19 CAR batches using the new Cocoon-based method and the reference manual method as a backup. Of the 14 enrolled patients for whom we generated products from parallel Cocoon and manual manufacturing, ten were infused with Cocoon-manufactured products, and four were infused with manual-manufactured products. Clinical outcomes for the Cocoon-manufactured products included six complete responses and three partial responses at 28 days after infusion. Two of the patients with partial response achieved a complete response by three months after infusion. The Cocoon-based process required five cleanroom entries and nine hours of hands-on time per product. By comparison, the reference manual process required eight cleanroom entries and 13 hours of hands-on time. Conclusions. The Cocoon Platform automated manufacturing method produced promising CD19 CAR T clinical outcomes compared to a reference manual method with lower hands-on time and a 60% complete response rate at 28 days and 80% complete response by three months.

</details>

## Health informatics and medical AI

### [Prioritizing patients by baseline gene expression across diseases: Promise and limitations](https://www.medrxiv.org/content/10.64898/2026.12.09.26370075v1)
*Skolnick, J.; Zhou, H.; Srinivasan, B. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.09.26370075 v1 · relevance 0.04

- **In one sentence**: A retrospective evaluation across 39 public datasets (cancer, sepsis, coronary artery disease, inflammatory disorders) testing whether baseline RNA expression profiles can rank patients by likely outcome, with rankings checked against withheld outcomes.
- **In plain words**: Before a patient starts treatment, doctors would like to know who is likely to benefit from it. This study asked whether a blood or tissue measurement of gene activity (the RNA profile) taken at the start could sort patients that way. Across 39 public datasets, patients at the bottom tenth of the ranking had unfavorable outcomes 55% of the time, versus 40% overall, and those at the top tenth had favorable outcomes 72% of the time, versus 61% overall.
- **Why it matters**: It tests whether a common, early molecular measurement could help match patients to treatments, which matters for personalized medicine. The authors frame the results as support for prospective trials rather than as proof of clinical use, and the gains shown are modest.
- **Background needed**: - RNA expression: a measure of how active each gene is in a sample at a given time.
- Baseline: the measurement taken before treatment starts.
- Ranking and tenths: patients are ordered from most to least likely to have a good outcome, and the top or bottom 10% are compared with the whole group.
- Withheld outcomes: the ranking is built without looking at results, then checked against the held-back results, which tests whether it predicts well on new cases.
- Favorable vs. unfavorable outcome: the study's labels for good and bad results, which vary by disease.
- Prognostic vs. diagnostic vs. treatment settings: the three types of question the datasets address (expected course of disease, presence of disease, and response to a specific therapy).
- Public datasets: previously collected patient data shared for reuse; the summary does not describe their specific methods. · level: research-level

<details><summary>Original abstract</summary>

Before treatment begins, can a patients RNA profile help identify whether that patient is likely to respond to a particular therapy? We evaluated this question using 39 public datasets covering cancer, sepsis, coronary artery disease, and inflammatory disorders. We ranked patients using RNA measurements taken at baseline and evaluated the rankings in patients whose outcomes had been withheld. Across treatment, prognostic, and diagnostic settings, unfavorable outcomes occurred in 55% of patients in the bottom tenth of the ranking, compared with 40% overall. Favorable outcomes occurred in 72% of patients in the top tenth, compared with 61% overall. In treatment datasets with clinical information, adding RNA improved identification of likely responders and likely nonresponders. Predictions were less informative for patients in the middle of the ranking. These findings support prospective studies to determine whether pretreatment RNA can help clinicians identify patients most and least likely to respond to a given therapy.

</details>

## Econometrics and applied economics

### [Distance Covariance for ICA-based Identification: Asymptotic Theory and Estimation](https://arxiv.org/abs/2612.18562)
*Mario Martinoli, Damiano Di Francesco, Alessio Moneta et al.* · `econ.EM` · arXiv:2612.18562v1 · relevance 0.11

- **In one sentence**: The paper derives the asymptotic (large-sample) distribution of a distance-covariance-based estimator for independent component analysis, including the case where the components are recovered from VAR reduced-form innovations while accounting for the uncertainty in those first-stage estimates.
- **In plain words**: The paper studies a statistical tool for separating hidden independent sources that are mixed together in economic time series data, such as shocks that drive several variables at once. The authors work out how precise the estimator is in large samples, including the extra uncertainty that comes from first estimating the VAR model. Simulations are reported as showing the estimator performs well in finite samples compared with other nonparametric alternatives.
- **Why it matters**: Economists use this kind of method to identify structural shocks and impulse responses without strong assumptions, and the paper aims to provide the theory needed to produce valid confidence intervals for them. The text does not go beyond this, so its practical impact is not established here.
- **Background needed**: - Vector autoregression (VAR): a model where each variable is regressed on past values of all variables; its residuals are "reduced-form innovations."
- Structural shocks and impulse responses: the underlying unobserved disturbances and how they propagate over time through the system.
- Independent component analysis (ICA): a method that finds a linear mixing of observed signals that makes the recovered components statistically independent.
- Distance covariance: a measure of dependence that equals zero only when two variables are independent, so it can be used to judge independence.
- Asymptotic theory: results describing how an estimator behaves as the sample size grows large, used to build confidence intervals and tests.
- Monte Carlo simulation: artificial data experiments used to check how a method performs in realistic sample sizes. · level: research-level

<details><summary>Original abstract</summary>

We establish the asymptotic properties of the distance covariance estimator for independent component analysis (ICA). We first derive its limiting distribution in a general setting and then extend the analysis to the case in which the independent components are estimated from the vector autoregressive (VAR) reduced-form innovations. Our results account for the estimation uncertainty of the reduced-form parameters and provide the basis for statistical inference on the contemporaneous impact matrix and the associated impulse responses. Monte Carlo simulations show that our estimator performs favorably in finite samples relative to alternative (semi-)nonparametric ICA estimator. Our outcomes provide a theoretical foundation for applications of ICA to models identification.

</details>

### [Two Routes to Validity: Nonstandard Standard Errors Are More Robust Than We Think](https://arxiv.org/abs/2612.17969)
*Peng Ding, Lihua Lei, Zifeng Zhang et al.* · `econ.EM` · arXiv:2612.17969v1 · relevance 0.05

- **In one sentence**: The paper shows that nonstandard standard errors (clustered, HAC, spatial) remain valid for regression t-tests under design-based restrictions, by establishing an approximate symmetry between the regressor of interest and the errors after adjusting for covariates, yielding two routes to validity.
- **In plain words**: Researchers often compute uncertainty measures for statistical estimates in ways that assume the data have certain patterns, such as observations being related within groups or across space and time. This paper asks why those uncertainty measures still tend to work even when the usual assumptions are not met. The authors argue there is a general principle: the test statistic behaves symmetrically in the variable of interest and in the errors, so one can make it valid either by conditioning on the variable of interest and restricting the errors, or the reverse.
- **Why it matters**: Many applied economists rely on clustered and related standard errors, so a single explanation for when they hold up could guide how they are chosen. The authors also point out that restrictions on the regressor, which comes from a known assignment mechanism, may be easier to justify than restrictions on unobserved errors; the text does not show how widely this changes practice.
- **Background needed**: - Regression: a method that estimates how one variable relates to others, with leftover "errors" for what the model misses.
- Standard errors: a measure of how uncertain an estimate is; a t-test uses it to judge whether an effect differs from zero.
- Standard errors that allow for dependence: adjustments for observations that are correlated within groups (clusters), over time (HAC), or across space.
- Model-based vs design-based inference: the first treats data as random draws from a model; the second treats randomness as coming from how treatment was assigned.
- Asymptotic exactness / conservativeness: whether a test's error rate is correct in large samples, or at most the stated level.
- Heteroskedasticity: error variance that differs across observations. · level: research-level

<details><summary>Original abstract</summary>

Nonstandard standard errors, a term coined by Angrist and Pischke (2009), were developed to accommodate heteroskedasticity and dependence in regression errors, yet many works have shown they continue to deliver valid inference without these assumptions when other restrictions are imposed on the regressor of interest, as common in design-based inference. Are these isolated surprises, or do they follow from a general principle? We provide a simple unified explanation for this robustness. Placing model-based and design-based inference in a common framework that does not require the observations to be independent or identically distributed, we establish an approximate symmetry of the regression t-statistic in the regressor of interest and the errors after adjusting for additional covariates. This symmetry yields two routes to validity: conditioning on the regressor and restricting the errors, or conditioning on the errors and imposing analogous restrictions on the regressor. We formalize the validity, in the form of asymptotic exactness or conservativeness, for regression t-tests with one-way clustered, two-way clustered, temporal HAC, and spatial correlation robust standard errors under parallel low-level assumptions. Importantly, the theoretical symmetry reveals a practical asymmetry: restrictions on unobserved errors are often difficult to justify, whereas the observed regressor and institutional knowledge of its assignment mechanism may offer a more transparent basis for choosing standard errors. We illustrate this alternative route in four applications with clustered, temporal, and spatial dependence.

</details>

## Economic theory

### [Territories of Competing Cascades above the Epidemic Threshold](https://arxiv.org/abs/2612.18328)
*Anirban Karmakar* · `math.PR` · arXiv:2612.18328v1 · relevance 0.04

- **In one sentence**: Studies a two-party seeding game on a sparse stochastic block model above the epidemic threshold, characterising seed territories beyond the lottery-contest approximation via Perron-vector weights, log-periodic corrections from eigenvalues outside the unit disc, random protection-set representations, and a growth-weighted share plus zero-sum transfer decomposition of payoffs.
- **In plain words**: Two parties each try to spread a competing message through a network by choosing where to start it. The paper asks how much of the network each party ends up reaching, and how that depends on how many starting points each party has and how the network is structured. The main approximation treats the contest like a lottery, and the authors work out the corrections to that approximation and what happens when communities are spreading on their own.
- **Why it matters**: Seeding contests between rival messages are a natural model for campaigns and competing information in social networks, so the strategic results on who is favoured and when equilibria exist may matter there. The text does not indicate applications beyond the stated theory and a village-network illustration from India, so the wider relevance is uncertain.
- **Background needed**: - Independent cascade: a model where a message passes from person to person, each link transmitting with some probability.
- Epidemic threshold: the spreading level above which a message reaches a large fraction (a giant component) of the network with positive probability.
- Stochastic block model: a random network with communities, where links within a community and across communities have different probabilities.
- Offspring matrix and Perron vector: a matrix describing how spreading multiplies between communities; its leading eigenvector gives each community's relative weight.
- Lottery contest and Blotto game: games where payoffs depend on each party's share of effort, as in allocating forces across battlefields.
- Strategic complements and substitutes: whether one party's extra effort makes the other's extra effort more or less valuable.
- Pure equilibrium: a stable choice of strategy for each party where neither wants to change. · level: research-level

<details><summary>Original abstract</summary>

Two parties seed rival messages that spread as competing independent cascades on a sparse stochastic block model. Above the epidemic threshold the resulting seeding game is, to first order, a lottery contest for the giant component in which a seed's weight is the Perron vector of the offspring matrix. We characterise seed territories beyond this first order. When every other eigenvalue lies inside the unit disc, territories are the lottery share plus an explicit periphery term. In general each eigenvalue outside the unit disc adds a log-periodic correction of predictable order, so the lottery approximation converges at rate $O(\varepsilon)$, $O(\varepsilon\log(1/\varepsilon))$ or $O(\varepsilon^{1-\alpha})$ in the seed density, and a negative eigenvalue makes the correction alternate with the parity of the number of generations before saturation. When each community is viral on its own the contest is tilted toward slower-growing communities, and as cross links weaken it becomes a lottery Blotto game of separate contests. A representation of territories by random protection sets extends them analytically to complex and slightly negative densities; a normal-families argument then shows that, for small budgets and at every allocation, the exact game has the lottery's curvature, so the favourite sees strategic complements, the underdog strategic substitutes, and a pure equilibrium exists. At moderate budgets an exact decomposition splits each party's payoff into a growth-weighted share of total reach plus a zero-sum transfer; the share term explains why the larger party is the favourite and diversifies toward the planner's target, while the transfer, small in levels, carries much of the marginal incentive. Village networks from India illustrate the regime in which each caste bloc is viral on its own.

</details>

## Game theory and algorithmic economics

### [Fair Division with Convertible Resources](https://arxiv.org/abs/2612.18418)
*Rong Luan, Minming Li, Xiaohui Bei* · `cs.GT` · arXiv:2612.18418v1 · relevance 0.16

- **In one sentence**: The paper studies envy-free fair division of indivisible goods and chores that may be converted into divisible resources at a multiplicative cost, bounding how many conversions are needed for exact envy-freeness under additive valuations.
- **In plain words**: When people must split items that cannot be cut, fairness can be hard to reach exactly. This paper looks at allowing some items to be converted into pieces that can be shared, but at a loss of value (for goods) or an added cost (for chores). It asks how few such conversions are enough so that no one wants another person's share.
- **Why it matters**: The text reports tight bounds: for goods, about n times the ceiling of 1/α conversions always suffice and can sometimes be needed, and for chores, n−1 suffice with ⌈(n−1)/α⌉ sometimes necessary. It also says envy-freeness is compatible with a restricted form of Pareto efficiency but may conflict with stronger forms. The abstract alone does not show how these results would be applied in practice.</number>
<parameter name="background">Fair division: splitting goods (things people like) or chores (things people dislike) among agents. Envy-free: no agent prefers another agent's bundle to their own. Indivisible items: items that cannot be cut into pieces. Additive valuations: an agent's value for a bundle is the sum of its values for the items. Multiplicative penalty: converting an item keeps only a fraction α of its value (goods) or multiplies its cost by α (chores). Pareto optimality: no allocation makes everyone at least as well off and someone strictly better off. Asymptotic tightness: the stated bound grows at the same rate as the worst-case example.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Indivisibility of resources is a fundamental obstacle to exact fairness in fair division, yet in many applications an indivisible item can be made shareable and hence divisible by reorganization or transformation. Such a conversion, however, may destroy value or create additional cost. Motivated by this trade-off, we study fair division with convertible items: goods or chores are initially indivisible, but items are allowed to be converted into divisible resources and allocated fractionally, subject to a multiplicative penalty. A converted good retains an $\alpha$ fraction of its value ($0<\alpha\leq 1$), whereas a converted chore incurs $\alpha$ times its original cost ($\alpha\geq 1$). Our central question is how many conversions are needed to guarantee exact envy-freeness. For additive goods with $n$ agents, we show that converting at most $n\lceil 1/\alpha\rceil$ items always suffices, independently of the total number of items. Moreover, for every fixed $\alpha\in(0,1]$, there are instances requiring a number of conversions linear in the number of agents, so this dependence on $n$ is asymptotically tight. For additive chores with $n$ agents, we show that $n-1$ conversions always suffice, while $\left\lceil (n-1)/\alpha\right\rceil$ may be necessary; hence, the dependence on $n$ is again asymptotically tight for every fixed $\alpha$. Finally, we examine Pareto efficiency and show that envy-freeness is compatible with a natural restricted Pareto optimality guarantee, but may conflict with stronger Pareto requirements.

</details>

### [The Fragility of EF1 Allocations](https://arxiv.org/abs/2612.18859)
*Alexander Konev, Tomasz Ponitka, Bart De Keijzer et al.* · `cs.GT` · arXiv:2612.18859v1 · relevance 0.10

- **In one sentence**: The paper shows that EF1 (envy-freeness up to one good) fair allocations of indivisible goods can be broken by tiny changes in one agent's valuation, and compares how many items must be reallocated to repair them under maximum Nash welfare and round-robin rules, under infinitesimal and arbitrary perturbations.
- **In plain words**: This paper studies how fragile a fair way of splitting up items is. When a group shares indivisible goods, a split is called EF1 if no one would prefer someone else's bundle after removing at most one item from it. The authors find that a very small change in one person's valuation of one item can break this fairness, and that with just two people, fixing it may mean moving up to a third of all items. They then compare how costly repairs are for several common fair-division rules.
- **Why it matters**: Real allocations (such as splitting tasks, assets or resources) are made on estimates that can change, so knowing which rules stay fair under small changes matters for practice. The paper's results are stated as bounds in the text; its broader relevance beyond this model is not established by the excerpt.
- **Background needed**: - Fair division: splitting goods among agents, where each agent has their own valuation of each item.
- Indivisible goods: items cannot be cut, so exact equal splits are often impossible.
- Envy-freeness up to one good (EF1): no agent prefers another's bundle after removing one item from that bundle.
- Maximum Nash welfare: a rule choosing the allocation that maximizes the product of agents' utilities.
- Round-robin: agents take turns picking their favorite remaining item.
- Perturbation: a small change to one agent's value for one item; infinitesimal means arbitrarily small, arbitrary means any size.
- Repair cost: the number of items that must be reallocated to restore EF1 after a change.
- Notation: n is the number of agents, m the number of goods, and Theta(n) means growth proportional to n. · level: research-level

<details><summary>Original abstract</summary>

Envy-freeness up to one good (EF1) is the gold standard for fair division of indivisible goods. The central message of this paper is that EF1 can nevertheless be fragile: an arbitrarily small perturbation in one agent's value for a single item can break EF1, and even with only $n=2$ agents, restoring EF1 may require reallocating $1/3$ of all items in the worst case. Although there always exists an allocation that is EF1 both before and after the perturbation, identifying such an allocation requires knowing in advance which item's value will change. We therefore establish a hierarchy of robustness among widely used fair-division rules. For maximum Nash welfare, the repair cost is tightly bounded by 1 for every $n\geq 2$ under infinitesimal perturbations, but rises to $m/2-O(1)$ under arbitrary perturbations, where $m$ is the number of goods. By contrast, for round-robin, the repair cost is $\Theta(n)$ in both regimes, depending on the number of agents, not goods.

</details>

## Mathematical finance

### [Feynman-Kac forward-backward interference for quantum option pricing](https://arxiv.org/abs/2612.18482)
*Boualem Djehiche, Bj\"orn L\"ofdahl* · `q-fin.CP` · arXiv:2612.18482v1 · relevance 0.17

- **In one sentence**: The paper builds a quantum circuit that prices European options by interfering forward and backward Feynman-Kac evolutions, using put-call parity, a Green-function correction for the payoff kink, a Fourier approximation, and Schrödingerization, and checks the result against a Black-Scholes put.
- **In plain words**: The paper looks at how a quantum computer might compute the fair price of a simple financial contract, a European option, which is the right to buy or sell an asset at a set price on a set date. The authors split the calculation into two halves that meet at an intermediate date and combine them using wave-like interference, a basic quantum effect. They report that, in idealised conditions, the measured result matches the price from their Fourier approximation for any choice of that intermediate date.
- **Why it matters**: Option pricing is a standard computational task in finance, so a quantum method for it is of interest to people studying quantum algorithms for finance. The text does not show practical speed-ups or hardware results; its checks are statevector simulations of a single Black-Scholes put, so its practical value is still unclear.
- **Background needed**: - Option: a contract whose payoff depends on an asset's price at a future date; a put pays when the price falls below a strike, a call when it rises above it.
- Black-Scholes formula: the standard closed-form price for European options, used here as a reference answer.
- Feynman-Kac formula: a link between random price movements and a partial differential equation that describes how values evolve over time; "forward" and "backward" versions run in opposite time directions.
- Put-call parity: a fixed relation between put and call prices that lets the authors work with one shared piece.
- Dirac source and Green function: a sharp spike at the payoff's kink and the standard tool for handling it mathematically.
- Fourier series: writing a function as a sum of sine and cosine waves.
- Schrödingerization: a technique for turning certain non-quantum equations into Schrödinger-type equations a quantum circuit can run.
- Statevector simulation: running a quantum circuit on a classical computer with exact amplitudes, without hardware noise. · level: research-level

<details><summary>Original abstract</summary>

We study quantum option pricing using the forward and backward forms of the Feynman-Kac formula. By conditioning at an intermediate date, the option value can be expressed as a pairing between a discounted forward distribution and a backward continuation value. We construct a quantum circuit that retains both evolutions in superposition and estimates their pairing by interference. For European puts and calls, put-call parity allows us to work with the common time value, which vanishes as the spot tends to zero or infinity. Subtracting intrinsic value introduces a Dirac source, which we remove by a Green-function correction. We approximate the remaining pricing equation by a Fourier series and apply Schr\"odingerization to solve it using a quantum circuit. We show that, with a continuous auxiliary coordinate and exact propagation, the interference measurement recovers the option price given by the Fourier approximation for any choice of intermediate date. For a Black-Scholes put, we compare the prices obtained from Qrisp statevector simulations with those obtained by solving the same equations directly on the auxiliary grid, by solving the Fourier pricing equation without the auxiliary coordinate, and by the Black-Scholes formula. This separates errors due to the circuit, the auxiliary grid and the Fourier approximation.

</details>

## Financial markets

### [From Prompt to Portfolio: Generative AI and Retail Investment](https://arxiv.org/abs/2612.17424)
*Valerie Baldinger* · `q-fin.GN` · arXiv:2612.17424v1 · relevance 0.10

- **In one sentence**: A study of how retail investors' adoption of generative AI for financial advice, staggered over time, relates to their new investment choices and portfolio holdings, using linked prompt, answer, and trading data.
- **In plain words**: The paper asks whether ordinary investors actually follow advice they get from generative AI chatbots when deciding where to put their money. The author looks at people who started using these tools at different times and compares their trades and holdings. The reported finding is that AI advice pushed new investments away from single stocks and toward low-cost index funds, and that investors followed this advice at high rates.
- **Why it matters**: It speaks to a practical question about whether AI tools change real financial behavior, not just what they say, which matters for consumer protection and market design. The summary gives only the headline findings, so the size and robustness of the effects cannot be judged from this text alone.
- **Background needed**: - Retail investors: individual people investing their own savings, as opposed to professional fund managers.
- Generative AI: chatbot-style software (such as large language models) that produces written answers to questions.
- Individual stocks vs. index funds: a single stock is one company's shares; an index fund holds many companies at once and usually has low fees.
- Portfolio allocation: how an investor's money is split across different assets.
- Staggered adoption: people began using the tool at different dates, which lets researchers compare users before and after they started.
- Implementation rate: the share of AI suggestions that investors actually carried out in their trades. · level: intermediate

<details><summary>Original abstract</summary>

Generative AI has become one of the most rapidly adopted technologies, and this adoption extends to financial advice. Do individuals act on this advice? I study the staggered adoption of generative AI for financial advice by retail investors and its effects on their investment decisions and portfolio allocations. AI advice shifts new investment away from individual stocks and toward low-cost index funds, with corresponding changes in portfolio holdings. Using data linking investors' prompts and AI answers to their transactions and portfolio holdings, I find high rates of advice implementation.

</details>

### [From statistical risk to trading regret under transaction costs](https://arxiv.org/abs/2612.17402)
*Kiseop Lee* · `q-fin.PM` · arXiv:2612.17402v1 · relevance 0.10

- **In one sentence**: The paper defines "trading regret" as the profit an uninformed trader gives up relative to an informed one who knows the true parameters of a mean-reverting price process with transaction costs, and derives a logarithmic regret bound with an explicit constant, plus a finite-horizon certificate for symmetric diffusions.
- **In plain words**: The paper asks how much money a trader loses simply because they do not know the true rules of a price that tends to drift back toward an average, while paying fees on each trade. The uninformed trader estimates those rules from prices as they arrive and updates the estimate at fixed intervals. The authors find that this lost profit grows only logarithmically with the trading horizon, and they illustrate the results with two standard price models.
- **Why it matters**: It gives a quantitative way to price the cost of not knowing a model, which matters for any strategy that must learn its parameters on the fly. The text does not say how the results compare with other regret analyses or whether they hold for real market data, so the practical reach is unclear from the abstract alone.
- **Background needed**: - Mean-reverting price: a price that tends to return toward a long-run level, like a spring pulled back to rest.
- Transaction costs: fees or spreads paid on each trade, which make frequent trading unprofitable.
- Trading regret: the gap between the profit of a trader who knows the model and one who must estimate it.
- Logarithmic regret: the gap grows very slowly (with log of the horizon), so learning costs little over time.
- Ornstein–Uhlenbeck model: a standard textbook model of a mean-reverting random price.
- Local time: a measure of how long a continuous random path spends near a level; used here for a simple estimator.
- Stationarity: the statistical behavior of a quantity does not change over time. · level: research-level

<details><summary>Original abstract</summary>

We study the cost of information asymmetry between two traders in a mean-reverting market with transaction costs. The informed trader knows the true model parameter, whereas the uninformed trader estimates it sequentially from the observed price process. We measure the economic cost of this informational difference by trading regret, defined as the uninformed trader's expected net-profit shortfall from the informed finite-horizon optimum. We derive a risk-to-regret relation using policy-specific Poisson correctors that account for inventory resets when trading bands change. Stationarity of the corrector at the informed optimum permits fixed-interval parameter updates and yields logarithmic regret with an explicit leading constant. For symmetric mean-reverting diffusions, an exact deficit identity gives a finite-horizon certificate for the informed value. Sign-drift and Ornstein--Uhlenbeck models provide explicit examples, with local time yielding a particularly simple estimator in the sign-drift case.

</details>

## Signal processing

### [Bayesian Learning of Graph-Based Interaction Potentials with Applications to Studying Animal Behavior](https://arxiv.org/abs/2612.18719)
*Daniel Waxman, Matthew Levine, Kurt Butler et al.* · `eess.SP` · arXiv:2612.18719v1 · relevance 0.16

- **In one sentence**: The paper treats learning the rules of interacting agents (such as animal groups) as a Bayesian inverse problem, jointly inferring an interaction graph and the functional form of pairwise messages, and frames this within graph signal processing.
- **In plain words**: The paper is about working backward from observed movements of a group, such as animals, to figure out the rules that govern how each member influences the others. The authors model each individual as a node in a network, with influence passed along the links, and they infer both which links matter and what the influence looks like. They say they tested this on a mix of simulated and real datasets, and that it recovers models already in the literature and suggests some new ones.
- **Why it matters**: Understanding how groups of animals coordinate is a central question in behavioral ecology, and this offers a probabilistic way to learn such rules from data. The text does not report specific accuracy results or comparisons, so its practical strength is not established from the excerpt alone.
- **Background needed**: - Interacting agents: many individuals whose movements depend on their neighbors, such as flocks or schools of animals.
- Identification problem: inferring the hidden governing equations of a system from its observed behavior.
- Graph: a set of nodes (individuals) joined by edges (who influences whom); graph signal processing studies signals living on such networks.
- Bayesian inverse problem: estimating unknown causes from observations while keeping track of uncertainty, by combining prior beliefs with data.
- Interaction potential: a function describing how strongly and in what way one agent's position affects another's motion. · level: intermediate

<details><summary>Original abstract</summary>

Systems of interacting agents --- for example, populations of animals --- form a mathematically interesting class of dynamical systems with complex emergent behaviors. We consider the "identification" problem, where the underlying dynamics must be recovered from data. We take a graphical approach to this problem, viewing interactions as messages passed over a graph; furthermore, we treat this problem as a Bayesian inverse problem, where the graph structure and the functional form of the messages are jointly inferred. This results in a new graph signal processing (GSP) perspective on the interacting agents problem. We explore how to recover models present in the literature, introduce new models that arise naturally from the GSP framing, and train and evaluate these models on a mix of synthetic and real-world datasets.

</details>

### [Attention-based Multi-Anchor Direct-Path Detection for Robust TDoA Localization](https://arxiv.org/abs/2612.17427)
*Ali Sourchap, Omid Esrafilian, David Gesbert* · `eess.SP` · arXiv:2612.17427v1 · relevance 0.05

- **In one sentence**: A joint attention-based neural network that reads the channel impulse responses of multiple anchors at once to pick the direct radio path and weight TDoA localization without hard NLoS exclusion, evaluated on ray-traced indoor scenes.
- **In plain words**: Indoor positioning often works by timing radio signals sent between a device and several fixed receivers ("anchors"). Walls and furniture cause reflected copies of a signal to arrive, and these can be mistaken for the direct path, which skews the position estimate. The authors train a neural network that looks at the signal records from all anchors together, estimates where the direct path most likely is for each one, and scores how likely each anchor has a clear line of sight.
- **Why it matters**: Most prior work handles each anchor separately and throws away clear-line-of-sight information from others, so using cross-anchor structure is a reasonable new angle for indoor positioning. The reported gains come from simulated, ray-traced scenes only, so how well they carry over to real buildings is not established by this text.
- **Background needed**: - TDoA (time difference of arrival): locating a device from differences in signal arrival times at several receivers.
- Anchor: a fixed receiver with a known position.
- CIR (channel impulse response): a record of how a radio signal's energy arrives over time, showing the direct path and reflections.
- Direct path / LoS vs NLoS: the straight, first-arriving signal path versus paths that are blocked and reflected.
- Multipath: signal copies bouncing off surfaces, which can mislead timing.
- Attention network: a neural network design that learns which parts of its input to weigh most.
- Ray-traced scenes: simulated environments where radio propagation is computed geometrically.
- Soft labels: training targets expressed as probabilities rather than hard yes/no answers. · level: research-level

<details><summary>Original abstract</summary>

Accurate indoor localization with time-difference-of-arrival (TDoA) requires reliable direct-path detection in each anchor's channel impulse response (CIR). In multipath-rich environments, reflected components can dominate the direct path, causing peak detectors to select a biased arrival. Most non-line-of-sight (NLoS) identification and mitigation approaches treat this as a per-anchor problem and operate on scalar range measurements, leaving cross-anchor structure unexploited. We propose a joint processing approach using an attention-based neural network operating on the full multi-anchor CIR matrix. For each anchor, the network predicts a direct-path placement distribution and a visibility score, which directly parameterize a residual-weighted TDoA framework without requiring hard NLoS exclusion. Supervised by channel-derived soft labels, the model captures spatial features rather than memorizing environment-specific geometry. Evaluations on ray-traced indoor scenes demonstrate that the proposed system achieves $91.96\,\%$ direct-path detection accuracy, $95.68\,\%$ LoS/NLoS classification accuracy, and a $2.33$~m mean localization error, outperforming all evaluated baselines in mean localization error. Furthermore, the model retains strong localization performance in an entirely unseen environment, whereas fingerprinting and range-based baselines degrade substantially.

</details>

## Audio and speech

### [WaveRL: Reinforcement Learning for Expressive Speech Distillation in Large Audio Language Models](https://arxiv.org/abs/2612.18324)
*Tianle Liang, Chong Deng, Yifu Chen et al.* · `cs.SD` · arXiv:2612.18324v1 · relevance 0.15

- **In one sentence**: WaveRL uses waveforms as a shared interface and GRPO-based reinforcement learning to transfer expressive speech generation from a specialized frozen TTS teacher into large audio language models, without requiring matched speech tokenizers.
- **In plain words**: Large audio language models can understand and answer in speech, but their voices often sound less expressive than dedicated text-to-speech systems. This paper proposes a way to pass the expressive skill from a specialized speech model to these general models: the model's own spoken output is turned into audio, and a frozen TTS system scores how likely that audio is under the target expressive style. The authors report relative gains of about 4 to 9 percent on two expressiveness benchmarks for two models, while general speech benchmark results are reported as largely preserved.
- **Why it matters**: Expressiveness is a practical gap for voice assistants, and the approach avoids the need for teacher and student to share the same speech vocabulary, which is a hurdle for mixing models with different tokenizers. The reported gains are moderate and come from the authors' own benchmarks, so the value depends on how well those measures reflect real listener preference.
- **Background needed**: - Large audio language models (LALMs): AI models that take speech in and produce text or speech out.
- Text-to-speech (TTS): systems that turn written text into spoken audio.
- Speech tokenizer / codebook: a way of chopping audio into discrete units that a model predicts, like words for sound; different systems use different ones.
- On-policy distillation: a student model learns from a teacher's feedback on the student's own outputs.
- Reinforcement learning with rewards: the model is nudged toward outputs that score well on a defined reward.
- GRPO (Group Relative Policy Optimization): a reinforcement learning method that compares several sampled answers to the same prompt and favors the better ones.
- Log likelihood: a score for how probable the teacher considers a given audio clip, given text and style conditions.
- VoiceBench, VStyle, EchoMind: benchmarks for speech understanding, speaking style, and expressive voice quality. · level: research-level

<details><summary>Original abstract</summary>

Large Audio Language Models (LALMs) must not only generate semantically correct responses but also produce natural, appropriate, and expressive speech. However, compared with specialized text-to-speech (TTS) models, current LALMs still lag in acoustic expressiveness. Transferring specialized TTS capabilities to LALMs is therefore an important direction for improving speech expressiveness. On-policy distillation (OPD) offers a promising approach to this transfer by leveraging teacher feedback on the student's outputs. However, conventional token-level OPD relies on compatible output representations between teacher and student models. Since LALMs and specialized TTS models often employ different speech tokenizers and codebook structures, directly matching their output distributions is challenging. We propose WaveRL, a reinforcement learning framework that uses waveforms as a common interface to distill expressive speech generation capabilities from specialized TTS models into LALMs without requiring shared speech vocabularies or explicit token alignment. Specifically, WaveRL decodes student-generated speech into waveforms and encodes them using a frozen TTS teacher. Given the response text and target expressive conditions, the teacher computes the candidate speech's conditional log likelihood as an acoustic reward. We combine this reward with semantic rewards and speech quality constraints, and employ Group Relative Policy Optimization (GRPO) to optimize the student policy. Experiments on Fun-Audio-Chat-8B and StepAudio2-mini show relative improvements of 8.4\% and 9.1\% in VStyle Overall, and 5.6\% and 4.4\% in EchoMind VES, respectively, over their respective base models. VoiceBench results further show that WaveRL largely preserves general speech understanding and interaction capabilities while improving speech expressiveness.

</details>

### [Difference in Task Performance on Sparse Speech Representations](https://arxiv.org/abs/2612.18817)
*Wenjie Peng, Chen Chen, Thomas Hain* · `eess.AS` · arXiv:2612.18817v1 · relevance 0.12

- **In one sentence**: The paper trains sparse autoencoders on three self-supervised speech features and analyses, through the Information Bottleneck framework, how six SUPERB downstream tasks respond to the sparsity level.
- **In plain words**: Modern speech systems first turn raw sound into internal numerical "representations" that can then be reused for many jobs, such as recognising words, identifying speakers, or detecting emotion. This paper asks how forcing those representations to be sparse, meaning only a few values are active at a time, changes how well each job is done. The authors found that different tasks react differently to sparsity, that the best sparsity level varies by task, and that phone recognition is the main case where the choice of input features matters much.
- **Why it matters**: The work gives a framework for understanding why one compact speech representation may suit some tasks and not others, which bears on the goal of a general-purpose speech representation. The text does not show how far these findings generalise beyond the tested features and tasks, so their wider importance is uncertain.
- **Background needed**: - Self-supervised learning (SSL): a model learns from unlabelled audio by predicting parts of the signal itself, producing general-purpose features.
- SUPERB: a public benchmark that scores speech representations on many downstream tasks.
- Autoencoder: a network that compresses input into a smaller code and then reconstructs it; sparsity means most code values are kept near zero.
- Information Bottleneck: a theory that a good representation keeps information relevant to the target label while discarding irrelevant detail.
- Downstream tasks named: speech enhancement (cleaning noisy audio), speaker identification, emotion recognition, phone recognition (spoken sound units), automatic speech recognition (transcription), slot filling (extracting meaning fields from speech or text).
- No-free-lunch theorem: no single method is best across all problems. · level: research-level

<details><summary>Original abstract</summary>

Learning speech representations that are useful for a variety of downstream tasks has received considerable attention, due to the outstanding properties of Self-Supervised Learning (SSL) trained models. Despite advancements in modelling methods, understanding the difference in task performance on representations is limited. Mainly motivated by the no-free-lunch theorem and speech production, this work investigates changes in task performance in sparse speech representations, providing interpretability analysis under the Information Bottleneck (IB) framework. Autoencoders with varying sparsity levels were trained using three SSL features, and evaluated on six tasks of SUPERB: Speech Enhancement (SE), Speaker Identification (SID), Speech Emotion Recognition (SER), Phone Recognition (PR), Automatic Speech Recognition (ASR) and Slot Filling (SF). Experiments show that: 1) different tasks manifest different degrees of sensitivity to the sparsity levels; 2) the optimal sparsity level for task performance varies; 3) the choice of SSL features has a limited impact on most tasks but with an exception of PR; 4) overall PR and ASR require more preservation of relevant information about the labels, while SID and SER demand more compression of irrelevant information, where the input quality can shift this trade-off to some degree. These findings can contribute to the design of a universal sparse speech representation learner.

</details>

## Control systems

### [Parameter-Adaptive Value Function Approximation using Differentiable MPC](https://arxiv.org/abs/2612.18248)
*Riccardo Zuliani, Alberto De Luca, Efe C. Balta et al.* · `eess.SY` · arXiv:2612.18248v1 · relevance 0.12

- **In one sentence**: The paper proposes a training-free way to update an existing terminal value function approximation in MPC when system parameters change, using a first-order sensitivity expansion with stated guarantees, validated in simulation for two data-driven constructions.
- **In plain words**: Model Predictive Control is a method that plans a robot's or process's actions over a short window looking ahead, which can make it short-sighted. A common fix is to add a correction term that estimates the cost of everything beyond that window, but building this estimate is costly and has to be redone whenever the system's settings change. This paper proposes a way to cheaply adjust an existing estimate to new settings, and reports simulation tests.
- **Why it matters**: Re-computing the long-horizon correction every time a parameter shifts is a practical bottleneck for controllers that must adapt on the fly. The text does not say how large the savings are or how it compares with other approaches beyond simulation validation, so its practical reach is uncertain.
- **Background needed**: - Model Predictive Control (MPC): at each step, solve a finite-horizon optimization over a short look-ahead window and apply only the first action.
- Cost-to-go / value function: the total future cost expected from a given state if the best actions are taken afterward.
- Terminal cost: an added penalty at the end of the planning window that stands in for the cost beyond it, reducing short-sightedness.
- Sensitivity-based first-order expansion: a linear approximation of how the solution changes when a parameter changes slightly, using derivatives.
- Training-free: the adaptation needs no new learning run.
- Differentiable MPC: an MPC solver whose outputs can be differentiated with respect to its inputs or parameters. · level: research-level

<details><summary>Original abstract</summary>

Model Predictive Control can be viewed as a finite-horizon, suboptimal approximation of an infinite-horizon optimization problem. A standard way to mitigate the resulting short-sighted behavior is to introduce a terminal cost that approximates the tail of cost-to-go beyond the prediction horizon, thereby capturing the infinite-horizon objective. These value function approximations, however, are expensive to construct and must be recomputed whenever system parameters change. In this paper, we propose a training-free algorithm to efficiently adapt an existing value function approximation to parameter changes with a sensitivity-based first-order expansion. We provide rigorous guarantees for our method and specialize it to two data-driven value function constructions, validating it in simulation.

</details>

### [Resilient Planning of Heterogeneous Robot Teams Under Signal Temporal Logic Specifications](https://arxiv.org/abs/2612.18953)
*Yibo Zhang, Naifu Zhang, Jinting Guan et al.* · `eess.SY` · arXiv:2612.18953v1 · relevance 0.11

- **In one sentence**: A hierarchical framework for heterogeneous multi-robot teams that assigns tasks by lexicographically minimizing temporal-relaxation metrics under STL deadlines, with a CBF-based safety filter enforcing inter-robot collision avoidance during execution.
- **In plain words**: This paper looks at how a team of different kinds of robots can keep handling emergency jobs that arrive and get cancelled at unpredictable times, each with strict timing rules. The authors split the problem in two: a mission-level planner reassigns robot task queues to limit how much each time window has to shrink, and a path-level controller keeps robots from colliding while they move. The text reports simulations in which the approach completes a high share of admissible tasks while avoiding collisions.
- **Why it matters**: Emergency-response robots must meet timing and safety requirements at the same time, and splitting a hard combined problem into layers is a common way to make it tractable in real time. The text reports only simulation results, so its practical value for real deployments is not yet shown.
- **Background needed**: - Heterogeneous robot team: robots with different capabilities working together.
- Task allocation: deciding which robot does which job and in what order.
- Signal temporal logic (STL): a formal language for timing rules such as "finish this within a time window."
- Temporal relaxation: loosening timing constraints by a measured amount when they cannot all be met.
- Lexicographic minimization: optimizing the most important criterion first, then the next, and so on.
- Control barrier function (CBF): a mathematical safety condition that a controller is forced to respect, here used to prevent robot collisions.
- Combinatorial complexity: the number of possible assignments grows so fast that exact solutions become impractical. · level: research-level

<details><summary>Original abstract</summary>

Online emergency-response missions necessitate heterogeneous robot teams to adapt to dynamic task arrivals and deletions under stringent temporal constraints while ensuring safety. However, directly solving the coupled task-allocation and trajectory-optimization problem is computationally intractable due to its inherent combinatorial complexity. This paper investigates the resilient planning problem for heterogeneous multi-robot teams subject to signal temporal logic (STL) specifications. We propose a hierarchical two-layer framework: at the mission level, a task planner updates robot queues by lexicographically minimizing temporal-relaxation (TR) metrics for bounded dwell-window shrinkage; at the execution level, a path planner guarantees inter-robot safety via a control barrier function (CBF)-based safety filter. The synergy between these layers enables real-time adaptation to safety-induced delays and dynamic mission updates. Simulation results demonstrate the efficacy and resilience of the proposed framework, achieving high budget-admissible task completion rates while maintaining collision-free execution.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 35 | 35 | 2 |
| Differential geometry | 22 | 22 | 2 |
| Partial differential equations | 41 | 41 | 2 |
| Harmonic analysis | 26 | 26 | 2 |
| Complex analysis | 7 | 7 | 2 |
| Operator algebras and spectral theory | 15 | 15 | 2 |
| Algebra | 38 | 38 | 2 |
| Representation theory | 21 | 21 | 2 |
| Number theory | 22 | 22 | 2 |
| Algebraic geometry | 22 | 22 | 2 |
| Topology | 17 | 17 | 2 |
| Dynamical systems | 11 | 11 | 2 |
| Combinatorics | 73 | 73 | 2 |
| Numerical analysis | 31 | 31 | 2 |
| Logic and foundations | 9 | 9 | 2 |
| Mathematical physics | 34 | 34 | 2 |
| Optimization and control | 45 | 45 | 2 |
| Statistics theory | 18 | 18 | 2 |
| Statistical methods and applications | 56 | 56 | 2 |
| AI industry news | 36 | 28 | 5 |
| Model architectures and training | 65 | 65 | 2 |
| Machine learning theory | 12 | 12 | 2 |
| Large language models | 66 | 66 | 2 |
| Computer vision | 132 | 132 | 2 |
| Reinforcement learning | 31 | 31 | 2 |
| AI safety and alignment | 37 | 37 | 2 |
| Interpretability | 7 | 7 | 2 |
| AI for mathematics | 8 | 8 | 2 |
| Robotics and embodied AI | 90 | 90 | 2 |
| Security and cryptography | 50 | 50 | 2 |
| Algorithms and complexity | 27 | 27 | 2 |
| Programming languages and formal methods | 20 | 20 | 2 |
| Systems and networking | 43 | 43 | 2 |
| Human-computer interaction | 52 | 52 | 2 |
| Information theory | 29 | 29 | 2 |
| High-energy theory and gravity | 80 | 80 | 2 |
| Statistical physics | 32 | 32 | 2 |
| Condensed matter | 48 | 48 | 2 |
| Particle physics | 59 | 59 | 2 |
| Nuclear physics | 7 | 7 | 2 |
| Quantum information and computing | 91 | 91 | 2 |
| Optics and atomic physics | 32 | 32 | 2 |
| Fluids and plasma | 27 | 27 | 2 |
| Biological physics | 4 | 4 | 1 |
| Climate, atmosphere and Earth | 6 | 6 | 2 |
| Cosmology | 24 | 24 | 2 |
| Galaxies | 33 | 33 | 2 |
| Exoplanets and planetary science | 14 | 14 | 2 |
| High-energy astrophysics | 29 | 29 | 2 |
| Stars and the Sun | 19 | 19 | 2 |
| Chemical physics | 17 | 17 | 2 |
| Materials science | 51 | 50 | 2 |
| Soft matter and polymers | 21 | 21 | 2 |
| AI for chemistry and materials | 19 | 18 | 2 |
| Biochemistry | 38 | 32 | 2 |
| Pharmacology and drug discovery | 2 | 2 | 0 |
| Computational and systems biology | 81 | 78 | 2 |
| Neuroscience | 100 | 96 | 2 |
| Genetics and genomics | 43 | 38 | 2 |
| Cell and molecular biology | 119 | 113 | 2 |
| Immunology and microbiology | 90 | 86 | 2 |
| Cancer biology | 35 | 32 | 2 |
| Ecology and evolution | 72 | 68 | 2 |
| Plant biology | 28 | 22 | 2 |
| Bioengineering and synthetic biology | 34 | 28 | 2 |
| Mathematical biology (arXiv) | 16 | 16 | 2 |
| Epidemiology | 12 | 8 | 2 |
| Infectious diseases | 9 | 6 | 2 |
| Public and global health | 15 | 12 | 2 |
| Psychiatry and neurology | 25 | 23 | 2 |
| Oncology | 5 | 4 | 2 |
| Health informatics and medical AI | 6 | 1 | 1 |
| Econometrics and applied economics | 14 | 14 | 2 |
| Economic theory | 3 | 3 | 1 |
| Game theory and algorithmic economics | 8 | 8 | 2 |
| Mathematical finance | 5 | 5 | 1 |
| Financial markets | 19 | 19 | 2 |
| Signal processing | 20 | 20 | 2 |
| Audio and speech | 9 | 9 | 2 |
| Control systems | 41 | 41 | 2 |

<!-- {% endraw %} -->
