# Research digest · 2026-12-14
<!-- {% raw %} -->

New papers posted from about 2026-12-13 to 2026-12-14 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Leveraging Canopy Position to Reveal Regulators of Photosynthesis in Energy Sorghum](https://www.biorxiv.org/content/10.64898/2026.12.10.772986v1)** (Computational and systems biology): Crops grown densely in fields have leaves at different heights that get different amounts of light, and their photosynthesis (the process of turning sunlight into sugar) varies accordingly. The authors sampled leaves from sunlit and shaded rows and from upper and lower canopy positions in five sorghum varieties grown in the field. They measured photosynthesis and gene activity, then built a map of which regulatory genes might control the photosynthesis-related traits.
- **[Additive Combinatorics and Quantum Information Theory](https://arxiv.org/abs/2612.18993)** (Quantum information and computing): This is a review article about how two areas of mathematics, one studying quantum computers and quantum information and the other studying patterns in sets of numbers, have started to borrow tools from each other. The authors describe how ideas from the second area have helped with tasks such as testing and learning quantum systems, and how they have produced new algorithms and mathematical insights. The text given is only the abstract, so it does not spell out specific results.
- **[Mapping Stem Cell Extracellular Vesicle Recipients Reveals Age-Dependent Retargeting](https://www.biorxiv.org/content/10.64898/2026.12.10.772984v1)** (Cell and molecular biology): Stem cells release tiny packets called extracellular vesicles that carry signals to nearby cells. This paper asks whether aging weakens muscle repair because stem cells make fewer of these packets, or because the packets end up going to the wrong cells. The authors built a method to map which cells receive the packets in muscle, and they report that aged muscle still makes plenty of packets but sends them preferentially to immune cells such as monocytes and macrophages.

## Probability

### [Matrix approximation of free stochastic differential equations](https://arxiv.org/abs/2612.18397)
*Jiaxin Wei, Zhi Yin* · `math.PR` · arXiv:2612.18397v1 · relevance 0.27

- **In one sentence**: The paper shows that large random Hermitian matrices evolving under stochastic differential equations have spectra that converge to those of their free-probability counterparts, with almost-sure convergence of normalized traces and operator norms under extra regularity.
- **In plain words**: The paper studies how a large grid of random numbers (a random matrix) that changes continuously over time behaves when its size grows. It compares this matrix's spread of eigenvalues, the characteristic values that describe its overall shape, with a idealized "free" version of the same process from noncommutative probability. The authors show the two converge as the matrix grows, and under extra smoothness conditions they get stronger, almost-sure convergence statements.
- **Why it matters**: Large-matrix limits of this kind are a standard way to replace messy finite random systems with cleaner limiting objects, which is useful in mathematical physics, random matrix theory and the analysis of large systems. The text does not say which specific applications it targets, so its wider reach is unclear from the abstract alone.
- **Background needed**: - Hermitian matrix: a square array of numbers equal to its own conjugate transpose; its eigenvalues are real and summarize its behaviour.
- Empirical spectral measure: the distribution of a matrix's eigenvalues, viewed as a probability distribution.
- Stochastic differential equation (SDE): an equation describing a quantity that evolves over time with both a deterministic drift and random noise (diffusion).
- Free probability: a version of probability for noncommuting random variables, where large random matrices behave like these abstract "free" variables.
- Weak convergence: convergence of distributions tested against nice functions.
- Locally Lipschitz: functions that are not too steep on bounded regions; "operator Lipschitz" is the matrix-analogue of this.
- Almost-sure convergence: convergence holding with probability one. · level: research-level

<details><summary>Original abstract</summary>

We consider Hermitian matrix-valued stochastic differential equations and their free counterparts with locally Lipschitz real coefficient functions applied by functional calculus. The drift satisfies the condition $u\alpha(u)\le c_\alpha(1+u^2)$ for some $c_\alpha\ge0,$ and the square of the diffusion kernel has quadratic growth. We prove that the empirical spectral measure of the matrix-valued equation converges weakly to that of the corresponding free equation. Moreover, under local operator Lipschitz regularity and strongly convergent deterministic initial matrix, we prove almost-sure convergence of normalized polynomial traces and operator norms, uniformly over finite collections of observation times in a compact interval.

</details>

### [Matrix-Product Factorization of Random Graphs](https://arxiv.org/abs/2612.17585)
*Mohammad Parsa Elahimanesh* · `math.CO` · arXiv:2612.17585v1 · relevance 0.25

- **In one sentence**: For fixed p in (0,1), the adjacency matrix of G(n,p) is asymptotically almost surely not a product of two simple-graph adjacency matrices; the proof goes via a degree-multiplicity argument combined with Bollobás's theorem on the uniquely maximal degree.
- **In plain words**: This paper asks whether a random network, with each possible link present independently with probability p, can be written as the "matrix product" of two other networks. The authors show that for almost all large random graphs this is impossible. Their argument rests on showing that, under the stated conditions, every vertex degree must appear at least twice, which a known result on the maximum degree then rules out.
- **Why it matters**: The result gives a clean negative answer to a structural question about random graphs, and it links graph factorization with classical degree results. The text does not say what wider applications it may have, so its broader significance is unclear from the abstract alone.
- **Background needed**: - Random graph G(n,p): n vertices, each pair joined independently with probability p.
- Adjacency matrix: a 0/1 grid recording which vertex pairs are linked.
- Matrix product of graphs: multiplying two 0/1 adjacency matrices, where entries count paths of length two.
- "Asymptotically almost surely": with probability tending to 1 as n grows.
- Vertex degree: the number of links at a vertex; the degree distribution is the multiset of these counts.
- Bollobás's theorem: a classical result that, in random graphs, the maximum degree is typically attained by a unique vertex.
- Balanced complete bipartite subgraph: a large set of vertices split into two equal groups with every cross pair linked. · level: research-level

<details><summary>Original abstract</summary>

For every fixed $0<p<1$, the adjacency matrix of the random graph $G(n,p)$ is asymptotically almost surely not a product of two adjacency matrices of simple graphs. We prove that, under a bound on the spread of the degrees and in the absence of a large balanced complete bipartite subgraph, factorability forces every vertex degree to occur at least twice. A classical theorem of Bollob\'as on the uniqueness of the maximum degree then gives the result.

</details>

## Differential geometry

### [Surfaces with Constant Principal Curvatures in Three-Dimensional Metric Lie Groups](https://arxiv.org/abs/2612.18890)
*Tarcios Andrey Ferreira, Fernando Manfio, Jo\~ao Paulo dos Santos* · `math.DG` · arXiv:2612.18890v1 · relevance 0.26

- **In one sentence**: The paper classifies surfaces with constant principal curvatures inside three-dimensional metric Lie groups, splitting the analysis into unimodular and non-unimodular cases, and shows these surfaces are homogeneous.
- **In plain words**: The paper studies curved surfaces sitting inside certain symmetric three-dimensional spaces, called metric Lie groups. It asks which surfaces have the same amount of bending in their two main directions everywhere, and finds a complete list of them. The authors report that these surfaces are all "homogeneous," meaning they look the same from every point on them.
- **Why it matters**: Surfaces with constant curvature features are a classical topic in geometry, and extending the classification to these broader three-dimensional spaces is a natural step. The text notes a contrast: in the unimodular case all such surfaces are minimal, while the non-unimodular case allows non-minimal examples. The abstract does not say what wider applications this has, so its significance beyond geometry is unclear.
- **Background needed**: - Surface: a two-dimensional sheet curved inside a three-dimensional space.
- Principal curvatures: the maximum and minimum bending of a surface at a point; constant means these values do not change across the surface.
- Minimal surface: a surface whose average bending is zero everywhere (like a soap film).
- Lie group: a space that is also a smooth group, so it has built-in symmetries that move every point to every other point.
- Metric Lie group: a Lie group equipped with a way to measure distances and angles.
- Unimodular: a technical property of the group's symmetry structure, splitting the spaces into two families.
- Homogeneous: looks the same around every point, so the symmetry acts transitively. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we classify surfaces with constant principal curvatures in tridimensional metric Lie groups, which can be distinguished between being unimodular and non-unimodular, showing that these surfaces are precisely the homogeneous surfaces. Moreover, in the unimodular case, such surfaces are always minimal, while in the non-unimodular case there are non-minimal examples.

</details>

### [Para-Hermitian geometry on the Lie group of the real hyperbolic space](https://arxiv.org/abs/2612.17768)
*Yamile Godoy, Silvio Reggiani* · `math.DG` · arXiv:2612.17768v1 · relevance 0.22

- **In one sentence**: The paper classifies left-invariant para-Hermitian structures on the simply connected solvable Lie group acting simply transitively on real hyperbolic space of dimension 2n, shows they lie in the Gadea-Masqué class W4 ⊕ W8 and are conformally flat para-Kähler, and integrates the associated para-magnetic flows.
- **In plain words**: The paper studies a particular symmetric geometric space built from a group of transformations that moves hyperbolic space around in a single, uniform way. The authors list all the ways to put a certain "para-complex" structure on that group, up to a natural notion of sameness. They find that every such structure is essentially the same as a flat, simple geometry up to rescaling, and they use this to solve the equations of motion for charged particles in this setting and describe their long-term behaviour.
- **Why it matters**: It is a complete classification in a concrete, well-defined case, and it links an abstract geometric classification to explicit solvable dynamics. The text does not say what wider applications it may have, so any further connection is uncertain.
- **Background needed**: - Lie group: a smooth space that is also a group, such as rotations or translations, with a structure that lets you multiply elements.
- Solvable, simply connected Lie group: a group built up in layers from abelian pieces, with no holes in its topology.
- Real hyperbolic space: a curved space of constant negative curvature; here of dimension 2n.
- Para-Hermitian / para-Kähler structure: an analogue of complex geometry where the square of the structure map is the identity rather than minus the identity, giving a split signature (n, n).
- Left-invariant: the structure looks the same when viewed from every point of the group.
- Conformal equivalence: two geometries that agree up to a local rescaling of distances.
- Gadea-Masqué classes: a standard classification of almost para-Hermitian manifolds into types labelled W1 to W8 by their torsion-like properties.
- Magnetic flow: the motion of a charged particle in a magnetic field, described as geodesic-like curves twisted by a force; para-magnetic is the split-signature analogue. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be the simply connected solvable Lie group acting simply transitively on the real hyperbolic space of dimension $2n$. In this article, we give the classification of left-invariant para-Hermitian structures on $G$ up to para-holomorphic equivalence. We prove that all these structures belong to Gadea-Masqu\'e class $\mathcal W_4 \oplus \mathcal W_8$ and are conformally equivalent to the flat para-K\"ahler metric on an open set of $\mathbb R^{n,n}$. As an application, we explicitly integrate the associated para-magnetic flows and study their global dynamics.

</details>

## Partial differential equations

### [Global well-posedness of classical solutions to the vacuum free boundary problem of the 3D degenerate compressible Navier-Stokes equations](https://arxiv.org/abs/2612.18132)
*Jiawen Zhang, Liang Zhao, Shengguo Zhu* · `math.AP` · arXiv:2612.18132v1 · relevance 0.18

- **In one sentence**: Proves global-in-time well-posedness of classical solutions to the vacuum free boundary problem for 3D barotropic compressible Navier-Stokes equations with density-dependent viscosity proportional to ρ^δ (δ>1), starting from small density near Sideris' expanding affine ideal-fluid motions, and shows convergence to compressible Euler solutions as the viscosity vanishes.
- **In plain words**: The paper studies how a gas or liquid that spreads out and leaves empty space (a vacuum) behaves over time, where the boundary between fluid and vacuum moves and the fluid's stickiness depends on its density. The authors show that, for small starting density and a suitable starting velocity, solutions exist and stay regular for all time, with the boundary handled carefully. They also find that the fluid's velocity cannot fade to zero in the long run, unlike the case of constant stickiness, and that the solutions approach the simpler no-friction fluid model.
- **Why it matters**: Vacuum free boundary problems are notoriously hard because the equations degenerate at the moving edge of the fluid, so global regularity results of this kind are a substantial step in the theory of compressible fluids. The connection to the inviscid Euler limit and to the density-dependent viscosity model is the main reason it matters; the abstract alone does not show how far the methods extend beyond this setting.
- **Background needed**: - Compressible Navier-Stokes equations: equations describing how a gas or fluid flows, compresses and spreads, including friction (viscosity).
- Vacuum free boundary: the moving edge where fluid density drops to zero and empty space begins.
- Density-dependent viscosity ρ^δ: the fluid's internal friction changes with its density; here it vanishes at the edge, causing degeneracy.
- Well-posedness: existence, uniqueness and stability of solutions; global means for all time.
- Classical solution: a solution smooth enough that the derivatives in the equations exist in the usual sense.
- Sobolev space H^s: a measure of smoothness, with integer s counting how many derivatives are square-integrable.
- Compressible Euler equations: the same fluid model with no viscosity; the paper's limit case.
- Sideris' affine motions: explicit expanding solutions of ideal (inviscid) fluids with compact support, used as the reference flow. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we establish the global-in-time well-posedness of classical solutions to the vacuum free boundary problem for the three-dimensional barotropic compressible Navier-Stokes equations with density-dependent viscosities proportional to $\rho^\delta$ ($\delta>1$). The initial density $\rho_0$ is sufficiently small, and the initial velocity $u_0$ is close to a velocity field generated by the expanding compactly supported affine motions of ideal fluids constructed by Sideris (Arch Rational Mech Anal 225:141-176, 2017). The momentum equations degenerate in both time evolution and spatial dissipation at the fluid-vacuum interface, making the propagation of velocity regularity near the vacuum particularly challenging. By analyzing the intrinsic singular structure of this degenerate system, we identify one class of admissible initial density profiles and establish global well-posedness for the local sound speed $\rho_0^{(\gamma-1)/2}\in H^s$, with integer $s\geq 3$, allowing discontinuities in its first-order derivatives across the moving boundary. For $s\geq 4$, the solutions are smooth up to the moving boundary. Moreover, in contrast to the constant-viscosity theory, we show that no global regular solution can have its velocity $L^\infty$ norm decay to zero as time tends to infinity. Finally, the global-in-time energy estimates are uniform with respect to the viscosity coefficients, yielding strong convergence of classical solutions of the degenerate compressible Navier-Stokes equations to those of the compressible Euler equations in $H^s$ (for any integer $s\geq 3$) for arbitrarily large time.

</details>

### [Diffusion--wave asymptotics and optimal decay rates of solutions to the damped compressible Euler system in $\RR^3$](https://arxiv.org/abs/2612.18065)
*Xiongfeng Yang, Zhen Yang* · `math.AP` · arXiv:2612.18065v1 · relevance 0.12

- **In one sentence**: Studies large-time behavior of small perturbations of the 3D compressible Euler system with linear damping around a nonzero constant state, establishing the fundamental solution, a diffusion-wave asymptotic profile, and optimal L^p decay rates split by whether the perturbation's mass is zero or nonzero.
- **In plain words**: This paper looks at how small disturbances in a gas or fluid, which is slowed by a friction-like damping, settle down over time in three-dimensional space. The authors build an approximate description of that settling, which behaves like a spreading, fading wave pattern, and prove how fast the leftover difference from that description shrinks. They also state how fast the disturbance decays, with the rate depending on whether the total amount of disturbance is nonzero or zero.
- **Why it matters**: Damped fluid equations are a standard model for how waves turn into diffusion over long times, so precise decay rates and profiles are the kind of result that underpins later stability and numerical work. The text does not say how this connects to specific applications, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Compressible Euler system: equations for the density, velocity and pressure of an inviscid (no internal friction) gas or fluid.
- Linear damping: an extra term that drains momentum, like friction, which turns wave motion into slower spreading motion.
- Small perturbation around a constant equilibrium: the solution is studied as a tiny deviation from a uniform, resting or steadily moving state.
- Damped wave equation and Helmholtz decomposition: tools for splitting a fluid field into curl-free and divergence-free parts and solving the linear part explicitly.
- Diffusion-wave asymptotics: the long-time behavior looks like a heat-type spreading profile with a wave-like front.
- L^p and Sobolev norms: standard ways of measuring the size of a function and its smoothness; decay rates are how fast these measures go to zero in time. · level: research-level

<details><summary>Original abstract</summary>

The present work investigates the diffusion-wave asymptotics and optimal time-decay rates for regular small perturbations of the three-dimensional compressible Euler system with linear damping around a non-zero constant equilibrium. The fundamental solution of the linearized damped Euler system is established via the explicit representation of the associated damped wave equation and Helmholtz decomposition. Global time decay of the perturbation in Sobolev norms is derived by coupling bounds on its lower-order spatial derivatives with higher-order energy estimates. An asymptotic profile is constructed from that of the linear damped wave structure, and the time decay of the deviation between the full perturbation and this profile is obtained in $L^p$ for all $1<p<\infty$. Optimal decay rates are finally classified according to whether the perturbation mass is nonzero or zero.

</details>

## Harmonic analysis

### [Sharp $L^p$ bounds for $k$-parameter spherical maximal function](https://arxiv.org/abs/2612.18176)
*Aswin Govindan Sheri, K. Jotsaroop, Joydwip Singh* · `math.CA` · arXiv:2612.18176v1 · relevance 0.28

- **In one sentence**: The paper proves sharp L^p bounds for a k-parameter spherical maximal operator on R^n, with anisotropic (direction-dependent) dilations, covering the strong spherical maximal function (k=n) and Stein's spherical maximal function (k=1), using a TT* argument adapted from earlier work, and gives a sharp counterexample showing the range of p is necessary.
- **In plain words**: The paper studies a averaging operator: for a function on space, it takes averages over spheres (shells) whose sizes can be stretched by different amounts along different axes, then takes the largest such average. The authors determine exactly which exponents p make this operator bounded in L^p spaces, and they show with an explicit example that the excluded range of p cannot be enlarged.
- **Why it matters**: Maximal averages over spheres are a central object in harmonic analysis, and pinning down the exact range of p for a family that interpolates between the classical Stein case and the strong case is a precise, checkable contribution. The text does not say how far the results reach beyond these special cases, so broader significance is unclear from this text alone.
- **Background needed**: - L^p space: functions whose p-th power is integrable; boundedness means the operator controls the size of the function in that norm.
- Spherical average: the mean value of a function over a sphere centred at a point.
- Maximal function: the supremum over all sphere sizes (here, over a multi-parameter family of sizes).
- Stein spherical maximal function (k=1) and strong spherical maximal function (k=n, using independent radii along each axis): the two classical cases this family contains.
- Anisotropic dilation: stretching by different factors in different coordinate directions.
- TT* argument: a standard functional-analysis trick that reduces a bound for an operator to one for its adjoint composed with itself.
- Sharp example: a function showing that the stated range of p cannot be extended. · level: research-level

<details><summary>Original abstract</summary>

Define the $k$-parameter $(1\leq k \leq n)$ spherical maximal function on $\mathbb{R}^n$ by $${M}_{k,n}f(x)=\sup_{\boldsymbol{r}\in(0,\infty)^k}|f\ast\sigma_{\boldsymbol{r}}(x)|,$$ using the anisotropic dilation $\delta_{\boldsymbol{r}}(u_1,\dots, u_n) := (r_1u_1,\dots,r_{k-1}u_{k-1},r_ku_k,\dots,r_k u_n)$. We establish sharp $L^p$ estimates for $f\rightarrow {M}_{k,n}f$ which include the strong spherical maximal function for $k=n$ and the Stein spherical maximal function for $k=1$. The proof is based on a $TT^*$ argument presented in \cite{chen_strong_max} suitably modified to the $k$-parameter setting. We also construct a sharp example for the necessity of the range of $p$ for the $L^p$ boundedness of ${M}_{k,n}$.

</details>

### [A Hilbert space counterexample to the invariant subset problem](https://arxiv.org/abs/2612.17942)
*Catalin Badea, Francisco Calderaro, Waleed Noor et al.* · `math.FA` · arXiv:2612.17942v1 · relevance 0.17

- **In one sentence**: The paper constructs a bounded operator on a separable infinite-dimensional complex Hilbert space for which every nonzero vector is hypercyclic for both the operator and its adjoint, with norm arbitrarily close to one, and it describes iterates and (essential) spectrum, using a modified coupled-block construction from the invariant subspace counterexample.
- **In plain words**: This paper is about a kind of linear map acting on an infinite-dimensional space of vectors, like an idealized version of a signal-processing or quantum-state transformation. The author builds such a map where, starting from almost any nonzero vector, repeated applications of the map (and of its mirror-image map) eventually visit a region arbitrarily close to every other vector. The construction is a modification of a recent method used to answer the invariant subspace problem, and the paper also reports on the map's spectrum, a set of numbers describing its key behaviour.
- **Why it matters**: It settles a question in operator theory by giving a concrete counterexample, which matters for specialists in that area. The text does not indicate wider applications, so any connection beyond functional analysis is uncertain.
- **Background needed**: - Hilbert space: an infinite-dimensional space generalising ordinary Euclidean space, with a notion of length and angle.
- Bounded linear operator: a linear map of such a space that does not stretch vectors by unbounded factors; its norm measures the largest stretch.
- Adjoint (T*): the operator's mirror image under the inner product.
- Hypercyclic vector: a vector whose orbit under repeated application of the operator comes arbitrarily close to every vector in the space.
- Invariant subspace problem: asks whether every operator has a nontrivial closed subspace that it maps into itself; the paper builds on a recent counterexample to a related version.
- Spectrum and essential spectrum: sets of complex numbers that describe where the operator fails to be invertible, with the essential spectrum ignoring small finite-rank perturbations. · level: research-level

<details><summary>Original abstract</summary>

We construct a bounded linear operator $T$ on (separable, infinite-dimensional, complex) Hilbert space such that every non-zero vector is hypercyclic for both $T$ and $T^*$. The norm of $T$ can be chosen arbitrarily close to one. We also describe further properties of the iterates of $T$ and $T^*$, as well as the spectrum and essential spectrum of $T$. The proof is based on a modification of the recent coupled-block construction yielding a counterexample to the invariant subspace problem.

</details>

## Complex analysis

### [Branch points and natural boundaries of solutions of nonlinear functional differential equations](https://arxiv.org/abs/2612.18014)
*Techheang Meng* · `math.CV` · arXiv:2612.18014v1 · relevance 0.12

- **In one sentence**: The paper studies a special pole-valued solution of nonlinear first-order functional differential equations near a fixed point, proving its existence and showing via analytic continuation that its singularities form a natural boundary on an infinite-sheeted Riemann surface.
- **In plain words**: The paper looks at a particular kind of equation where the unknown is a function that relates its value at a point to its value at a scaled or shifted point. It shows that a special solution with a pole (a point where the function blows up) at a fixed point exists, and that it can be extended beyond its original domain. The extension either stays single-valued or becomes multivalued, with singularities that fill a boundary the function cannot cross.
- **Why it matters**: Knowing that one singularity forces a whole structure of singularities is a precise, structural statement about how these equations behave, which may matter for complex dynamics and the theory of functional equations. The text does not indicate applications beyond this mathematical setting, so wider significance is uncertain.
- **Background needed**: - Functional differential equations: equations where the unknown function's behaviour at one point is tied to its values at other points, often via a scaling map.
- Fixed point: a point the governing map leaves unchanged.
- Pole: a point where a function's value becomes infinite, like 1/z at z = 0.
- Analytic continuation: extending a complex function beyond its original region while keeping it smooth.
- Riemann surface: a multi-layered domain on which a multivalued function (one with branches) becomes single-valued on each sheet.
- Natural boundary: a curve the function cannot be extended across, because singularities accumulate along it.
- Nevanlinna theory: a framework measuring how fast meromorphic functions grow and how often they take given values. · level: research-level

<details><summary>Original abstract</summary>

We study a special solution of some nonlinear first-order functional differential equations (FDEs) near a fixed point, which admits a pole at the fixed point. The existence of such solutions will be proved, and we will see that these special solutions can be analytically continued either to a single-valued function or to a multivalued function on an infinite-sheeted Riemann surface with a natural boundary. From the existence of one singularity, we can describe the structure of the singularities using the FDEs. We will use various tools, including Nevanlinna theory of composite functions and Nevanlinna theory on the complex plane and on the unit disk, to prove our results.

</details>

### [Bloch radius for meromorphic harmonic mappings](https://arxiv.org/abs/2612.18179)
*Md Firoz Ali, Shaesta Azim* · `math.CV` · arXiv:2612.18179v1 · relevance 0.10

- **In one sentence**: The paper shows that the Bloch radius is infinite for every planar meromorphic harmonic mapping in the class Har_p(D) with a simple pole at a point p in (0,1), and illustrates this with a normalized meromorphic harmonic Koebe mapping.
- **In plain words**: The paper studies a family of smooth maps of the unit disk that are built from two pieces: an ordinary function with a single blow-up point (a pole) at a fixed point p inside the disk, plus the complex conjugate of another ordinary function. The question is how large a disk around each point can be mapped in a one-to-one way, a quantity called the Bloch radius. The authors prove that for every map in this family this radius is infinite, which is a stronger statement than the finite positive lower bounds found in earlier work on related subclasses.
- **Why it matters**: The result removes the need for a finite bound in this setting, and the text notes that it recovers the known result for ordinary meromorphic functions, which suggests it fits a broader pattern linking harmonic and analytic maps. The text does not say what applications, if any, lie beyond complex analysis, so the wider significance is uncertain.
- **Background needed**: - Analytic function: a complex function that is smooth and differentiable in the complex sense on its domain.
- Harmonic mapping: a map of the plane given by an analytic part plus the conjugate of another analytic part; it is more flexible than an analytic function.
- Meromorphic: analytic except at isolated poles, points where the function blows up.
- Unit disk D: the set of complex numbers with modulus less than 1.
- Bloch radius: the largest radius of a disk around a point on which the map stays one-to-one (schlicht), with a normalization; here it is the quantity shown to be infinite.
- Koebe mapping: a classical extremal example used to test sharp bounds for univalent (one-to-one) functions. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we investigate the Bloch radius $B_f$ of planar meromorphic harmonic mappings $f = h + \overline{g}$ belonging to the class $Har_p(\mathbb{D})$, where $h$ is analytic in $\mathbb{D} \setminus \{p\}$ with a simple pole at $p \in (0,1)$ and $g$ is analytic in $\mathbb{D}$. While recent works have established positive lower bounds for the radii of schlicht disks across normalized subclasses such as $K$-quasiregular, $(K,K')$-elliptic, and open mappings in $Har_p(\mathbb{D})$, we prove that $B_f = \infty$ for every mapping $f \in Har_p(\mathbb{D})$. We also illustrate this phenomenon via a normalized meromorphic harmonic Koebe mapping and note how it recovers the corresponding result for analytic meromorphic functions.

</details>

## Operator algebras and spectral theory

### [Gromov-Hausdorff continuity of quantum projective spaces](https://arxiv.org/abs/2612.18417)
*Jens Kaad, David Kyed* · `math.OA` · arXiv:2612.18417v1 · relevance 0.13

- **In one sentence**: The paper shows that the quantum metric structure on Mikkelsen and Hartmann's quantum projective spaces depends continuously on the deformation parameter q in Rieffel's quantum Gromov-Hausdorff distance, and recovers the classical Fubini-Study metric as q tends to one.
- **In plain words**: The paper studies a family of "quantum" versions of projective spaces, which are shapes used in geometry, indexed by a number q. It asks whether these shapes change smoothly as q changes, using a way of measuring distance between quantum spaces. The authors find that they do, and that when q reaches the value one the usual classical distance on projective space is recovered.
- **Why it matters**: It gives a precise sense in which a quantum deformation of a familiar space converges back to the classical one, which matters for the study of noncommutative geometry. The text does not say more about wider applications, so the broader significance is uncertain.
- **Background needed**: - Operator algebras: rings of bounded operators on a Hilbert space, used to describe "noncommutative" (quantum) spaces.
- Quantum metric structure: a way of assigning distances to a noncommutative space, typically via a Lip-norm on its algebra.
- Quantum projective space: a quantum analogue of the space of lines through the origin in complex space, here with deformation parameter q.
- Gromov-Hausdorff distance: a measure of how far apart two metric spaces are in shape; Rieffel's version extends it to quantum spaces.
- Fubini-Study metric: the standard distance on classical complex projective space.
- Continuity in q: the claim that small changes in q produce small changes in the quantum space, measured by the quantum distance. · level: research-level

<details><summary>Original abstract</summary>

We study the quantum metric structure on the quantum projective spaces discovered by Mikkelsen and the first named author, and prove that these vary continuously in the deformation parameter q with respect to Rieffel's quantum Gromov-Hausdorff distance. In the commutative case, we show that the quantum metric structure agrees with that arising from the classical Fubini-Study metric on the underlying projective space, and thus obtain the classical metric as the limit when the deformation parameter tends to one.

</details>

### [Automorphisms of the Calkin algebra preserve the Fredholm index](https://arxiv.org/abs/2612.19007)
*Ilijas Farah* · `math.OA` · arXiv:2612.19007v1 · relevance 0.12

- **In one sentence**: The paper shows that every automorphism of the Calkin algebra preserves the Fredholm index, and as a consequence that no automorphism maps the image of the unilateral shift to the image of its adjoint, answering a 1973 question of Brown, Douglas and Fillmore.
- **In plain words**: The paper concerns a structure built from bounded operators on an infinite-dimensional space, modulo the compact ones (the Calkin algebra), and the symmetries of that structure. It asks whether such symmetries must respect a counting quantity called the Fredholm index, which measures how far an operator is from being invertible. The text reports that they always do, and uses this to settle a question posed in 1973 about the shift operator and its adjoint.
- **Why it matters**: A question open since 1973 is answered, which matters to specialists in operator theory and the classification of C*-algebras. The text itself is short, so its wider significance (for example, for the Brown-Douglas-Fillmore theory of extensions) is not something it spells out.
- **Background needed**: - Bounded operators: linear maps on an infinite-dimensional Hilbert space (think of infinite matrices acting on sequences).
- Compact operators: a small, well-behaved class of operators; the Calkin algebra is the quotient of all bounded operators by the compact ones.
- Automorphism: a structure-preserving relabelling of an algebra onto itself.
- Fredholm index: an integer attached to an operator that is "almost invertible"; it counts the mismatch between kernel and cokernel dimensions.
- Unilateral shift: the operator that shifts a sequence one place, and its adjoint (the backward shift).
- Brown, Douglas and Fillmore (1973): the paper that studied extensions of algebras by compact operators. · level: research-level

<details><summary>Original abstract</summary>

Every automorphism of the Calkin algebra preserves the Fredholm index. In particular, no automorphism sends the image of the unilateral shift to the image of its adjoint, answering a 1973 question of Brown, Douglas and Fillmore.

</details>

## Algebra

### [Proof of the Abelian Quotients Conjecture for Finite Groups](https://arxiv.org/abs/2612.17646)
*Kyu-Hwan Lee, Fedor Levkovich-Maslyuk, Viktor Mirjani\'c et al.* · `math.GR` · arXiv:2612.17646v1 · relevance 0.30

- **In one sentence**: The paper proves that for a finite p-group G, the minimal permutation degree of G/G' (its abelianization) is at most that of G, which extends to all finite groups G with abelian quotient G/N, settling a conjecture of Kovács and Praeger.
- **In plain words**: This is about symmetry: every finite group can be realized as a set of ways of shuffling a certain number of objects, and the question is how few objects are needed. The paper shows that when you simplify a group by collapsing it into an abelian (order-independent) version, you never need more objects than before. This answers a question that two mathematicians, Kovács and Praeger, had posed.</plain>
<parameter name="why">The result settles a previously open conjecture, which is the main reason it matters. The text does not say what wider applications it has, so any broader connection is unclear from this text alone.
- **Background needed**: - Finite group: a set of symmetries (rearrangements) with a finite number of elements, combined by composition.
- Permutation representation: a way of realizing the group as rearrangements of a finite set of objects; the degree is how many objects are needed.
- mu(G): the smallest such number of objects for faithful (no information lost) representations of G.
- Normal subgroup N: a subgroup that is stable under conjugation, so G/N is again a group.
- Abelian group: one where the order of combining elements does not matter; G' (the commutator subgroup) is the smallest subgroup whose quotient is abelian.
- p-group: a group whose size is a power of a prime p.
- Conjecture: a plausible statement not yet proved, here originally proposed by Kovács and Praeger.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

For a finite group $G$, let $\mu(G)$ be the least degree of a faithful permutation representation of $G$. We prove that $\mu(G/G')\leq\mu(G)$ for every finite $p$-group $G$, which implies that $\mu(G/N)\le\mu(G)$ for all finite groups $G$ and normal subgroups $N$ such that $G/N$ is abelian. This resolves the conjecture originally made by Kov\'acs and Praeger in the affirmative.

</details>

### [Non-metric Levi-Civita products on Lie algebras](https://arxiv.org/abs/2612.17599)
*Javier R\'andez-Ib\'a\~nez, Gil Salgado* · `math.RA` · arXiv:2612.17599v1 · relevance 0.27

- **In one sentence**: The paper studies Levi-Civita-type products on Lie algebras induced by a nondegenerate bilinear form with no symmetry assumed, using Koszul-type identities, and recovers and extends known criteria for when these products are flat or left-symmetric, and characterizes flat ones and Milnor algebras.
- **In plain words**: This paper is about a way of multiplying the elements of an algebra (a set with a rule for combining its elements) that is built from a bilinear form, a kind of two-input measuring rule. Classical versions of this construction assume a symmetry condition, and the authors drop that assumption. They use general identities of Koszul type to decide when the resulting products are "flat" (no curvature-like obstruction) or "left-symmetric," and they give characterizations of these cases and of the Milnor algebras.
- **Why it matters**: The work extends classical results from settings where a symmetry is assumed to the more general non-symmetric case, which clarifies how far those older results depend on that assumption. The text does not indicate specific applications; its connections are to differential geometry and the theory of Lie and left-symmetric algebras, which I am not certain about beyond what the abstract states.
- **Background needed**: - Lie algebra: a vector space with a bracket operation that is antisymmetric and satisfies the Jacobi identity; it encodes infinitesimal symmetries.
- Nondegenerate bilinear form: a two-input scalar rule under which no nonzero element is orthogonal to everything, like a non-degenerate inner product.
- Levi-Civita product: a canonical way to define a product from a metric that is torsion-free and compatible with it; here generalized to drop symmetry requirements.
- Koszul identities: algebraic identities that express such products in terms of brackets and the form.
- Flat product: one whose associated curvature-type expression vanishes.
- Left-symmetric (pre-Lie) product: a product whose associator is symmetric in its first two inputs.
- Milnor algebra: a specific class of algebras singled out in the paper; the text does not define it further. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study Levi-Civita products defined by a nondegenerate bilinear form, without assuming any kind of symmetry, by means of Koszul-type identities on a Lie algebra $\mathfrak{g}$. We recover and generalize classical results on when the associated products are flat or define left-symmetric products on the Lie algebra $\mathfrak{g}$. We characterize flat Levi-Civita products, as well as the well-known Milnor algebras.

</details>

## Representation theory

### [Additive-multiplicative double Poisson vertex algebras](https://arxiv.org/abs/2612.18068)
*Zhuyang Li* · `math.QA` · arXiv:2612.18068v1 · relevance 0.33

- **In one sentence**: The paper introduces additive-multiplicative double Poisson vertex algebras and shows, via a graded Lie algebra, that their structures correspond bijectively to Maurer–Cartan elements of that algebra.
- **In plain words**: This is a research paper in algebra about a new kind of algebraic structure that combines two ways of "combining" quantities, addition and multiplication, in a setting that already generalizes Poisson structures. The authors build a special type of graded Lie algebra, a bookkeeping object for symmetries, and show that the structures they want can be encoded as solutions to a single equation inside it. The text gives no examples or further applications.
- **Why it matters**: The work extends a line of research on double Poisson and vertex algebras, which appear in the study of integrable systems and mathematical physics. The abstract does not state any concrete applications, so its wider significance is unclear from the text alone.
- **Background needed**: - Poisson algebra: an algebra with a bracket that obeys the Leibniz rule, used to model classical mechanics.
- Vertex algebra: an algebraic framework from conformal field theory, with operations indexed by a variable.
- Double Poisson structure: a noncommutative generalization of a Poisson bracket.
- Graded Lie algebra: a Lie algebra whose elements carry a degree, used as bookkeeping for symmetries.
- Maurer–Cartan element: a solution of a quadratic equation in a graded Lie algebra; it encodes a structure on the underlying object.
- Bijective correspondence: a one-to-one match between two sets. · level: research-level

<details><summary>Original abstract</summary>

Motivated by double Poisson vertex algebras, double multiplicative Poisson vertex algebras and Poisson $H$-pseudoalgebras, we introduce additive-multiplicative double Poisson vertex algebras. Starting from an additive-multiplicative analogue of the graded Lie algebra governing double Lie algebra structures, we construct a graded Lie algebra whose Maurer--Cartan elements correspond bijectively to additive-multiplicative double Poisson vertex algebra structures.

</details>

### [Whittaker coefficients of cuspidal representations of symplectic and even orthogonal groups](https://arxiv.org/abs/2612.17567)
*Erez Lapid, Zhengyu Mao, Kazuki Morimoto* · `math.NT` · arXiv:2612.17567v1 · relevance 0.14

- **In one sentence**: The paper proves Whittaker period formulas for strongly generic cuspidal automorphic representations of symplectic and quasi-split even orthogonal groups over number fields (under temperedness at archimedean places), thereby establishing the Lapid-Mao conjectures in these cases.
- **In plain words**: The paper concerns a precise identity in pure mathematics that links two kinds of number-theoretic data attached to symmetry groups: certain "Whittaker coefficients," which are integrals that pick out a special kind of signal, and a special value of an L-function, which encodes deep arithmetic information. The authors prove that this identity holds for a broad class of objects, using a reduction to local calculations at each place of the number field. The text indicates that the argument covers the symplectic case and the even orthogonal case, with the orthogonal result then deduced for the special orthogonal group.
- **Why it matters**: The Lapid-Mao conjectures predict how Whittaker coefficients relate to L-values, and the text says this work completes them for these groups under the stated temperedness assumption. Its importance lies in connecting this framework to the broader Langlands program, but the abstract alone does not show what further consequences follow.
- **Background needed**: - Automorphic representations: symmetry-invariant functions on adelic quotients of groups, the central objects of the Langlands program.
- Cuspidal and generic: "cuspidal" means the representation has no simple piece-by-piece decomposition; "generic" means it admits a Whittaker model (a realization via a specific character).
- Whittaker coefficient/period: an integral of an automorphic form against a character on a unipotent subgroup; it measures how the form behaves along that subgroup.
- L-function and adjoint L-value: analytic functions encoding arithmetic data; the adjoint L-value is a specific special value attached to the group's Lie algebra representation.
- Symplectic and orthogonal groups: classical matrix groups preserving a bilinear form; "even orthogonal" and "special orthogonal" are variants.
- Number field and places: global fields such as the rationals and their completions at primes (nonarchimedean) and at the real/complex embeddings (archimedean).
- Temperedness: a growth condition on representations, close to the Ramanujan-type bounds.
- Theta correspondence and descent: standard tools relating representations of different groups.
- Local constants, Howe test vectors, formal degree: technical local ingredients used to pin down the constants. · level: research-level

<details><summary>Original abstract</summary>

We establish Whittaker period formulas for strongly generic cuspidal automorphic representations of symplectic groups and quasi-split even orthogonal groups over number fields, assuming temperedness at every archimedean place. In the orthogonal case, our main result is formulated for the full orthogonal group and allows arbitrary automorphic extensions of the generic character to its reflection stabilizer. We deduce the corresponding formula for the special orthogonal group as a corollary. Together with the symplectic result, this proves the Lapid-Mao conjectures for symplectic and quasi-split even special orthogonal groups under the stated temperedness assumption. The formulas relate Whittaker coefficients to the Petersson pairing, the adjoint L-value, and canonical local Whittaker forms, with the predicted finite factors. The proof combines symplectic automorphic descent with theta correspondence to reduce the global statement to the determination of local constants. At nonarchimedean places, including those of residue characteristic two, these constants are computed using explicit Howe test vectors and root exchange. At archimedean places, an argument using Plancherel density extends the formal-degree method from discrete series to tempered representations.

</details>

## Number theory

### [Torsion subgroups of Jacobians of intermediate modular curves](https://arxiv.org/abs/2612.18787)
*Elvira Lupoian* · `math.NT` · arXiv:2612.18787v1 · relevance 0.09

- **In one sentence**: For a modular curve X sitting between X_0(N) and X_1(N) with N a prime at least 5, the paper shows that the torsion of Jacobian(X) over the field of definition of the cusps is generated by cuspidal divisor classes, up to p-primary torsion for primes p dividing 6k, where k is the degree of X → X_0(N).
- **In plain words**: The paper studies a family of geometric objects called modular curves, which are built from integer-related symmetry groups. It looks at the group of "torsion" points on a curve's Jacobian, a structure that encodes its rational-point symmetries, and asks whether these points all come from a simple, explicitly described set called the cusps. The authors show that this holds for these intermediate curves, except possibly for some pieces of order related to a few small primes.
- **Why it matters**: Describing torsion points of Jacobians of modular curves helps in understanding rational points on these curves, a central question in arithmetic geometry. The text does not say what follow-on results it enables, so its wider reach is unclear from this text alone.
- **Background needed**: - Modular curve: a algebraic curve whose points parametrize elliptic curves with extra structure; X_0(N) and X_1(N) are standard examples.
- Jacobian: an abelian variety (a higher-dimensional analogue of a torus) attached to a curve.
- Torsion subgroup: the points of finite order in the Jacobian, forming a finite group.
- Cusps: special points added to a modular curve, here defined over a number field.
- Divisor classes supported on cusps: the simple torsion points generated by differences of cusps.
- p-primary torsion: the part of the torsion group whose order is a power of a prime p. · level: research-level

<details><summary>Original abstract</summary>

Let $X$ be a modular curve lying between $X_0(N)$ and $X_1(N)$ for a prime $N \ge 5$. In this paper, we prove that the torsion subgroup of the Jacobian of $X$ defined over the field of definition of the cusps is generated by classes of divisors supported on cusps, up to $p$-primary torsion with $p$ dividing for $6k$, where $k$ is the degree of the cover $X \rightarrow X_0(N)$.

</details>

### [Global saddle selection and exact absolute-instability boundaries for convection in porous media with throughflow](https://arxiv.org/abs/2611.17614)
*Oleg N. Kirillov* · `physics.flu-dyn` · arXiv:2611.17614v1 · relevance 0.08

- **In one sentence**: For the Darcy-Prats porous-media convection problem with horizontal throughflow, the paper proves that one off-axis pair of saddle points always governs the absolute-instability threshold, derives that threshold analytically, extends the result to several generalized flow models, and links the selected saddles to the elliptic curve 11a3 to obtain convergent series expansions.</one_liner>
<parameter name="plain">The paper studies when a small, localized disturbance in a fluid soaked through a porous material, such as sand or foam, with a steady sideways flow, starts to grow and spread at a fixed spot rather than just drifting away. The authors show that one specific pair of mathematical solutions controls this growth across the whole range of parameters considered, which gives a single exact formula for the heating needed to trigger it. They also carry the same result over to related models, such as flow with stronger drag, a magnetic field, and metal foam, and report that higher resistance or a vertical magnetic field raises the threshold.</plain>
<why>The work turns a question that is usually answered numerically into an exact, provable boundary, which may be useful for checking computer models of flow in porous media. The text does not indicate applications beyond these model problems, so its wider significance is uncertain.</why>
<background>
- Porous convection: heat-driven fluid motion through a permeable solid, such as groundwater or a metal foam.
- Throughflow: a steady sideways flow of the fluid that the convection must work against.
- Rayleigh number (Ra) and Péclet number (Pe): dimensionless measures of heating strength and flow speed.
- Absolute versus convective instability: a disturbance that grows in place (absolute) versus one that grows only while being carried away by the flow.
- Saddle points and contour deformation: the mathematical tools used to decide which solutions contribute to the growth of a disturbance.
- Elliptic curve: a standard object from number theory, here used as a tool for writing series expansions; the text is research-level and the physical link is stated only briefly.
</background>
<difficulty>research-level</difficulty>

<details><summary>Original abstract</summary>

In the Darcy-Prats problem, horizontal throughflow leaves the temporal onset of convection unchanged but raises the heating required for a localized disturbance to grow at a fixed point. The saddle equations give five candidates, but only the saddles reached by deformation of the Fourier contour contribute to the growth. For $Ra>\pi^2$, $Pe>0$ we prove that the same off-axis pair contributes throughout the domain: no Stokes transition can change its contribution. Its growth gives a unique analytic absolute threshold, first reached by the lowest vertical mode. Rescaling transfers the selection to Forchheimer drag, transverse rolls of a power-law fluid, anisotropic permeability, an open upper boundary and a vertical magnetic field. A shift of the same growth function accounts for interphase heat exchange in a model of metallic foam. At prescribed throughflow the threshold increases strictly with either resistance coefficient. In particular, a vertical magnetic field raises the absolute threshold at fixed P\'eclet number. Tabulated thresholds check the reduction. Algebraic elimination gives the boundary polynomial, and frequency recovery selects its physical branch. At the Darcy level the selected saddles trace an arc of the elliptic curve 11a3, a degeneration of a genus-two family at nonzero shifted levels. Series inversion on this arc gives an integer weak-throughflow series and an all-order strong-throughflow expansion. Rational certificates establish the exact convergence radii of both series on the selected sheets.

</details>

## Algebraic geometry

### [The moduli of curves is stably rational for $g\leq 10$](https://arxiv.org/abs/2612.18104)
*\'Angel David R\'ios Ortiz* · `math.AG` · arXiv:2612.18104v1 · relevance 0.27

- **In one sentence**: The paper proves that the moduli space of complex genus-g curves is stably rational for all g up to 10, extending the known result for g up to 6 by Kollár and Schreyer.
- **In plain words**: The paper studies the space that catalogues all possible shapes of smooth curves with a given number of holes (the genus g). It shows that this space is "stably rational" for genus up to 10, meaning it can be described by coordinates after adding some extra simple dimensions. The previous known range was genus up to 6.
- **Why it matters**: Rationality questions about moduli spaces are classical problems in algebraic geometry, and extending the range from g ≤ 6 to g ≤ 10 is a concrete advance. The provided text is only the abstract, so I cannot say which methods were used or how far the result connects to other problems.
- **Background needed**: - Algebraic curve: the solution set of polynomial equations in complex variables; a "genus" counts its holes (a circle-like loop has genus 1).
- Moduli space: a geometric space whose points each represent one curve up to isomorphism.
- Rational variety: one whose points can be parametrized by rational functions, roughly "as simple as projective space."
- Stably rational: rational after multiplying by a projective space, a weaker and more flexible notion.
- Kollár and Schreyer: earlier work establishing this property for genus up to 6. · level: research-level

<details><summary>Original abstract</summary>

We prove that the moduli space of complex curves of genus $g$ is stably rational for $g\leq10$, extending the theorem of Koll\'ar and Schreyer for $g\leq6$.

</details>

### [Algebraic families of non-conjugate maximal tori](https://arxiv.org/abs/2612.19016)
*Sergei Gaifullin* · `math.AG` · arXiv:2612.19016v1 · relevance 0.11

- **In one sentence**: The paper constructs smooth affine threefolds X_r whose automorphism groups contain r-parameter algebraic families of non-conjugate maximal tori.
- **In plain words**: The paper is about shapes (algebraic varieties) that are three-dimensional and smooth, and about the symmetry transformations of those shapes. A maximal torus is a largest well-behaved "rotation-like" subgroup of the symmetries, and conjugate tori are those that can be matched up by a change of coordinates. The author builds a series of such shapes, one for each number r, where the tori come in an r-parameter family that cannot all be matched up with one another.
- **Why it matters**: The text is a short abstract, so its wider significance is unclear from it alone. It seems to concern how many genuinely different maximal tori a single space can have, a question about the structure of symmetry groups of algebraic varieties.
- **Background needed**: - Algebraic variety: a space defined by polynomial equations, here a smooth affine threefold (three-dimensional, with no points at infinity and no singularities).
- Automorphism group: all transformations of the space that preserve its algebraic structure.
- Torus: a commutative group of symmetries that behaves like a product of circles (over the complex numbers, a product of multiplicative groups).
- Maximal torus: a torus not contained in any larger torus of the group.
- Conjugacy: two subgroups are conjugate if one becomes the other after a change of coordinates by a group element.
- Parameter family: a continuous (algebraic) collection of objects indexed by r numbers. · level: research-level

<details><summary>Original abstract</summary>

We introduce a seria of smooth affine threefolds $X_r$ such that the variety $X_r$ admits $r$-parameter family of conjugacy classes of maximal tori in automorphism group.

</details>

## Topology

### [The metastable theory of Poincar\'e thickenings](https://arxiv.org/abs/2612.17700)
*John R. Klein* · `math.AT` · arXiv:2612.17700v1 · relevance 0.09

- **In one sentence**: The paper gives an obstruction to realizing a Poincaré thickening with a prescribed stable tangent fibration, describes the homotopy fiber of the stabilization map in the metastable range when that obstruction vanishes, and derives an obstruction and an infinite loop space approximation for embedded thickenings in a disk.
- **In plain words**: This is a research paper in topology, the study of shapes and how they can be deformed and embedded. It asks when a space that behaves like a thickened copy of a manifold (a "Poincaré thickening") exists with a given tangent-direction structure, and when such objects can be fitted inside a disk. The text reports a test that decides whether this can be done and a description of the relevant mapping structure in a certain range of dimensions, and it notes smooth versions in an appendix.
- **Why it matters**: The text gives no stated applications beyond the embedding and infinite loop space statements, so its wider significance is unclear from this abstract alone. It appears to sit in the classical program relating manifolds, embeddings and homotopy theory, but I cannot say more without the full paper.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space, such as a sphere or a surface.
- Thickening: a larger space that wraps around a shape, like a fat neighborhood of a curve.
- Tangent fibration: a record of how the directions at each point of a shape are arranged, stabilized by adding extra dimensions.
- Homotopy theory: classifying spaces by continuous deformations rather than exact shape; a "fiber" is the set of pieces lying over a point under such a map.
- Metastable range: a band of dimensions where simple approximations of these invariants become accurate.
- Infinite loop space: a space with a structure that lets it be built like a group repeatedly; used as a clean approximation to a more complicated space.
- Obstruction: a computable quantity that is zero exactly when the object can be built. · level: research-level

<details><summary>Original abstract</summary>

We give an obstruction to the existence of a Poincar\'e thickening with prescribed stable tangent fibration. When the obstruction vanishes, we describe the homotopy fiber of the stabilization map in the metastable range. As an application, we give an obstruction to the existence of embedded thickenings in a disk and an infinite loop space approximation to the space of such embeddings. Smooth analogs are treated in an appendix.

</details>

### [Adams Classes as Characteristic Numbers via the Pontrjagin-Thom Isomorphism](https://arxiv.org/abs/2612.18149)
*Yuxuan Li* · `math.AT` · arXiv:2612.18149v1 · relevance 0.08

- **In one sentence**: The paper gives a cobordism-side (manifold-theoretic) reading of the Adams spectral sequence for stable stems, assigning characteristic-number formulas to bar representatives of Tor classes over the Steenrod algebra, and recovers the Lannes-Miller Kervaire-invariant formulas and computes formulas for h_i h_j and the Burklund-Xu family h_j^3.</one_liner>
<parameter name="plain">Mathematicians use a bookkeeping tool called the Adams spectral sequence to work out the stable homotopy groups of spheres, which are hard to compute directly. This paper translates that tool into the language of geometry, describing each algebraic piece as a property of framed manifolds (shapes with extra structure), via a generalized version of the Pontrjagin-Thom correspondence. The text says it recovers a known formula for Kervaire invariant classes and derives formulas for several further classes.
- **Why it matters**: It offers a concrete geometric way to read off algebraic classes in a central computation of algebraic topology, which may help with explicit calculations. The abstract does not show how far the general procedure reaches beyond the examples named, so its broader impact is uncertain from the text alone.
- **Background needed**: - Stable homotopy groups of spheres: a basic, hard-to-compute family of invariants measuring how spheres can be wrapped around one another.
- Pontrjagin-Thom isomorphism: a correspondence between these groups and cobordism classes of framed manifolds (manifolds with extra structure that lets them be compared through boundaries).
- Adams spectral sequence: an iterative algebraic method for approximating those groups, built from Ext/Tor over the Steenrod algebra (a ring of operations on cohomology).
- Characteristic numbers: numerical invariants of a manifold computed from its geometry, used here to assign values to algebraic classes.
- Kervaire invariant: a mod-2 invariant of framed manifolds, central to the examples named. · level: research-level

<details><summary>Original abstract</summary>

The Pontrjagin-Thom isomorphism identifies the stable homotopy groups of spheres with the cobordism groups of stably framed manifolds. The Adams spectral sequence is a powerful tool for computing the stable homotopy groups of spheres. This paper studies how the Adams spectral sequence can be interpreted geometrically on the cobordism side, following Laures and Lannes-Miller. Building on the generalized Pontrjagin-Thom isomorphism for manifolds with corners, we give a cobordism-theoretic interpretation of the Adams tower and establish a general procedure that assigns a characteristic-number formula to each bar representative of a class in Tor over the Steenrod algebra. More precisely, for a framed manifold arising as the deepest corner of an $(O,\text{fr})^n$-manifold, the corresponding Adams $E_2$-class is evaluated by an explicit characteristic-number formula. As applications, we recover the characteristic-number formula for Kervaire invariant classes in Lannes-Miller and compute formulas for the Adams 2-line classes $h_i h_j$ and for the Adams 3-line Burklund-Xu family $h_j^3$.

</details>

## Dynamical systems

### [Connes-Stormer Bernoulli shifts of same entropy are isomorphic](https://arxiv.org/abs/2612.17299)
*Remus Nicoara, Sorin Popa* · `math.OA` · arXiv:2612.17299v1 · relevance 0.14

- **In one sentence**: The paper proves that Connes–Størmer Bernoulli shifts on the hyperfinite II₁ factor are classified up to conjugacy by entropy alone, with the conjugacy preserving the canonical Cartan subalgebra, and equivalently that classical Bernoulli shifts of equal entropy are measurably conjugate while also matching their equal-product equivalence relations up to finite changes of coordinates.
- **In plain words**: The paper studies a family of random-like processes, called Bernoulli shifts, which are built from repeated independent choices from a finite set of symbols. It shows that two such processes are essentially the same, in a precise sense of being able to translate one into the other, exactly when they have the same entropy, a number that measures their randomness or information content. The text describes the proof as building the translation step by step, using a dyadic (binary-halving) structure and a synchronized coding scheme to handle auxiliary parts.
- **Why it matters**: This settles a classification question for these shifts by showing entropy is the only invariant, which matters for the theory of operator algebras and ergodic theory. The text does not discuss wider applications, so any further connections are beyond what it shows.
- **Background needed**: - Bernoulli shift: a process of independent repeated draws from a finite set, viewed as a symmetry or transformation acting on sequences.
- Entropy: a single number measuring the randomness or information rate of such a process; here, equal entropy is the matching criterion.
- Conjugacy: a structure-preserving translation between two systems that shows they are the same up to relabeling.
- Hyperfinite II₁ factor: a specific infinite-dimensional algebra of quantum-style observables, the noncommutative analogue of a measure space.
- Cartan subalgebra: a distinguished commutative piece of such an algebra that the conjugacy is required to preserve.
- Equivalence relation and finite changes of coordinates: a way of grouping sequences that differ in only finitely many positions.
- Measurable conjugacy: a translation that respects probability measures, allowing exceptions on sets of zero probability. · level: research-level

<details><summary>Original abstract</summary>

We prove that the Connes--St{\o}rmer Bernoulli shifts of the hyperfinite II$_1$ factor are classified up to conjugacy by their entropy. The conjugacy can be chosen to carry the canonical Cartan subalgebra of one shift onto that of the other. Equivalently, two classical Bernoulli shifts with finite bases of equal entropy admit a measurable conjugacy that also identifies their equal-product equivalence relations on finite changes of coordinates. The proof first removes finitely many integer constraints from substitutions of equal weight. It then constructs an isomorphism over a dyadic odometer by successive extraction of fair bits, with simultaneous control of generation and finite changes. A Bernoulli clock and a synchronized variable-length coding remove the auxiliary factors.

</details>

### [Reducible Zero Lyapunov Invariant Curves in Strongly Dissipative Quasiperiodically Forced 2D Maps](https://arxiv.org/abs/2612.18302)
*Rafael Martinez-Vergara, Joan Carles Tatjer* · `math.DS` · arXiv:2612.18302v1 · relevance 0.14

- **In one sentence**: The paper studies a family of strongly dissipative, quasiperiodically forced 2D maps and proves existence and persistence results for reducible invariant curves, including a zero normal Lyapunov exponent surface in parameter space, and a connecting invariant surface between close invariant curves.
- **In plain words**: The paper looks at a simple mathematical model of a system that is pushed by a rhythm that never exactly repeats, such as two frequencies that are not in a whole-number ratio. The authors show that certain smooth, stable patterns in the one-dimensional version of the model survive when a second variable is added, and that under some conditions the system settles onto a compact, connected set that attracts every trajectory. The text describes these results as established for sufficiently small forcing strengths.
- **Why it matters**: Quasiperiodic forcing appears in models of driven physical and engineering systems, so results on when stable structures persist under such forcing are of interest to specialists. The abstract does not state applications, so any wider connection is uncertain from the text alone.
- **Background needed**: - A discrete dynamical system is a rule that maps a state to a new state at each time step; an orbit is the sequence of states it produces.
- Quasiperiodic forcing means an outside influence driven by an irrational frequency ratio, so it never exactly repeats.
- An invariant curve is a closed curve in state space that the dynamics map back onto itself; "reducible" means the dynamics on it can be turned into a simple rotation by a change of coordinates.
- Lyapunov exponents measure how fast nearby orbits separate or converge; a zero normal exponent marks a borderline case between attraction and repulsion in the direction transverse to the curve.
- Dissipative means the system loses volume over time, so orbits tend to settle onto attracting sets.
- Analytic and smooth refer to the degree of mathematical regularity of the functions involved; "pi-antisymmetric" is a symmetry condition specific to the paper. · level: research-level

<details><summary>Original abstract</summary>

In this work we introduce a family of strongly dissipative quasiperiodically forced nonlinear two-dimensional discrete dynamical systems given by $F(x,y,\theta)=(h(x)+b_0g(\theta)+y,b_1x,\theta+\omega)$ where $(x,y,\theta)\in\mathbb{R}^2\times\mathbb{T}$, $\omega\not\in2\pi\mathbb{Q}$, $(b_0,b_1)\in\mathbb{R}^2$, $h\colon\mathbb{R}\to\mathbb{R}$ and $g\colon\mathbb{T}\to\mathbb{R}$ are smooth functions. This family is a natural extension of the quasiperiodically forced one-dimensional family of nonlinear discrete dynamical systems given by $(x,\theta)\to(h(x)+b_0g(\theta),\theta+\omega)$. Assuming $|b_0|$ and $|b_1|$ are sufficiently small, we establish the following results. If the map $h$ is constrained in suitable sense by a linear map, then there exists a compact and connected invariant set that attracts every orbit. Under weaker assumptions on $h$, any $\pi$-antisymmetric analytic reducible invariant curve of the one-dimensional system persists in the two-dimensional system. If $h$ depends on a parameter $a\in\mathbb{R}$, we prove that there is a smooth surface $a=a(b_0,b_1)$ in the parameter space on which there exists a $\pi$-antisymmetric analytic reducible invariant curve with a zero normal Lyapunov exponent. Finally, if two smooth invariant curves are sufficiently close, then there exists a normally attracting invariant surface connecting them.

</details>

## Combinatorics

### [Stability theorems for subsequence sum sets](https://arxiv.org/abs/2612.18945)
*Jagannath Bhanja* · `math.CO` · arXiv:2612.18945v1 · relevance 0.15

- **In one sentence**: The paper proves stability results: when the subsequence sum set of a sequence of natural numbers is only slightly larger than its minimum possible size, the sequence must lie inside a short arithmetic progression, with analogous results for a subset-sum variant.
- **In plain words**: The paper studies lists of whole numbers and all the totals you can make by adding up some of their entries. It is known that these totals are as few as possible exactly when the list is an evenly spaced run of numbers. The authors show that if the set of totals is only a little bigger than that minimum, the list must still be packed inside a fairly short evenly spaced run.
- **Why it matters**: This is a stability result: it says near-extremal cases look like the extremal case, not just that the extremal case is unique. The excerpt does not say what applications it has, so its wider significance is unclear from the text alone.
- **Background needed**: - Sequence of natural numbers: a list of positive whole numbers (repeats allowed).
- Subsequence sum set: all values obtained by adding up some entries of the list.
- Arithmetic progression: numbers spaced by a fixed step, such as 3, 6, 9, 12.
- Extremal result: a theorem saying a quantity is smallest only in one specific configuration.
- Stability theorem: a follow-up saying that configurations close to the extremal one must resemble it.
- Subset sum variant: the same idea but using each entry at most once in a different setup; the excerpt gives few details. · level: research-level

<details><summary>Original abstract</summary>

It is well known in additive combinatorics that the subsequence sum set of a sequence of natural numbers is minimized if and only if the sequence is an arithmetic progression with the common difference and the initial term being the same. In this paper, we prove that if the subsequence sum set contains a few more terms than the lower bound, then the sequence must be contained in such an arithmetic progression whose length is not large. We also prove similar results for a variant of the subset and subsequence sum sets.

</details>

### [Symplectic graphs over finite rings with a unique nonzero proper ideal via affine designs](https://arxiv.org/abs/2612.17979)
*Anwita Bhowmik, Bart De Bruyn, Sergey Goryainov et al.* · `math.CO` · arXiv:2612.17979v1 · relevance 0.11

- **In one sentence**: The paper links symplectic divisible design graphs over finite commutative local rings with a unique nonzero proper ideal to divisible design graphs built from affine designs, classifies those coefficient rings into two families, and distinguishes graphs with identical divisible-design parameters by whether the canonical partition has an independent transversal.
- **In plain words**: The paper studies a family of networks (graphs) whose vertices and connections come from arithmetic on small finite number systems. It shows how these graphs are tied to a known construction based on affine designs, which are structured ways of grouping points into blocks. The authors also sort the relevant number systems into two families, and find that graphs with the same overall parameters can still be told apart by a finer structural property.
- **Why it matters**: The result is a precise structural link between two constructions in combinatorics, and it shows that matching numerical parameters do not guarantee the same graph. The text does not indicate wider applications, so its reach beyond algebraic combinatorics is unclear.
- **Background needed**: - Graph: a set of vertices joined by edges.
- Divisible design graph: a graph whose vertices split into equal-sized groups (classes), with a regular pattern of edges within and between groups; its parameters summarize this pattern.
- Affine design: a collection of blocks (subsets of points) with a regular intersection pattern, taken from affine geometry.
- Finite commutative local ring: a finite set with addition and multiplication where order of multiplication does not matter and there is a single maximal ideal (a special subset closed under multiplying by ring elements).
- Ideal: a subset of a ring closed under addition and multiplication by any ring element.
- Symplectic graph: a graph defined from a symplectic form, a bilinear pairing used in linear algebra.
- Canonical partition and independent transversal: the partition is the grouping of vertices into classes; a transversal picks one vertex per class, and it is independent if the picked vertices share no edges. · level: research-level

<details><summary>Original abstract</summary>

We establish an explicit connection between symplectic divisible design graphs over finite commutative local rings with a unique nonzero proper ideal and divisible design graphs constructed from affine designs. We also prove that the coefficient rings under consideration belong to exactly two families. The corresponding symplectic graphs have identical divisible-design parameters but distinguished by the existence of an independent transversal of the canonical partition.

</details>

## Numerical analysis

### [An efficient two-grid mixed finite element method for the Swift--Hohenberg equation](https://arxiv.org/abs/2612.17618)
*Quan Bui, Liet Vo* · `math.NA` · arXiv:2612.17618v1 · relevance 0.23

- **In one sentence**: Stability and error estimates for a two-grid mixed finite element scheme, combined with Crank–Nicolson time stepping, applied to the Swift–Hohenberg equation.
- **In plain words**: This paper looks at a faster way to compute approximate solutions of the Swift–Hohenberg equation, a model for pattern formation in systems such as fluids and chemical mixtures. The method solves the hard nonlinear problem on a coarse grid first, then solves a simpler linear problem on a fine grid. The authors report proofs that the approach is stable and accurate, plus tests showing it reaches the same accuracy as the standard method while running much faster.
- **Why it matters**: Many simulations of pattern-forming physics are limited by computing cost, so a method that keeps accuracy while cutting run time is useful. The reported speedup of about 21.5 on the finest mesh is from the authors' own experiments, and its value for other problems is not established by this text.
- **Background needed**: - Partial differential equation: an equation describing how a quantity changes in space and time.
- Swift–Hohenberg equation: a nonlinear model used to describe spontaneous pattern formation (stripes, spots).
- Finite element method: a standard way to approximate solutions by splitting space into small pieces (a mesh).
- Mixed finite element method: a variant that approximates an extra related quantity alongside the main one, often used to handle derivatives more accurately.
- Two-grid method: solve a hard nonlinear problem on a coarse mesh, then correct with a linear solve on a fine mesh.
- Crank–Nicolson: a standard time-stepping scheme that is second-order accurate in the time step.
- Error estimate and stability: proofs bounding how far the approximation is from the true solution, and that small inputs do not cause blow-up. · level: research-level

<details><summary>Original abstract</summary>

This paper is concerned with the stability and error estimates of a two-grid mixed finite element method for the Swift--Hohenberg equation. The proposed method combines the Crank--Nicolson time discretization with a two-grid finite element approximation, in which the nonlinear problem is solved on a coarse grid followed by a linearized problem on a fine grid. A new stability estimate is established for the coarse-grid approximation, and optimal error estimates of order $O(h^{q+1}+H^{2(q+1)}+\tau^2)$ are derived for the fine-grid approximation. Numerical experiments are also provided to validate the theoretical results and demonstrate the computational efficiency of the proposed method. The numerical results show that the two-grid method achieves the same convergence order as the standard fully implicit mixed finite element method while significantly reducing the CPU time, with a speedup of approximately $21.5$ on the finest mesh.

</details>

### [Convergence of ALE interface tracking methods for fluid-structure interaction with a moving interface](https://arxiv.org/abs/2612.17789)
*Buyang Li, Qiqi Rao, Pengtao Sun* · `math.NA` · arXiv:2612.17789v1 · relevance 0.18

- **In one sentence**: Proves optimal-order error estimates for a fully discrete, monolithic P_k-P_{k-1}-P_k ALE finite element scheme (k>=2) for fluid-structure interaction with a solution-dependent moving interface, including geometric errors from the unknown interface motion, and adds an initial correction term to achieve these rates.</one_liner>
<parameter name="plain">This paper studies how accurately a computer simulation can predict a fluid interacting with a flexible structure, such as blood pushing on a vessel wall, when the boundary between them moves as part of the solution. The authors show that their numerical method converges at the best possible rate as the mesh is refined, once an extra correction term is added at the start. They also check this with two-dimensional test computations.
- **Why it matters**: Reliable error bounds are what let engineers trust moving-boundary simulations, which matter in biomechanics, aeronautics and similar fields. The text is limited to the mathematical analysis and a few 2D experiments, so its reach beyond these settings is not something the abstract establishes.
- **Background needed**: - Fluid-structure interaction (FSI): fluid flow and a deforming solid influence each other.
- Finite element method: splitting a domain into small pieces (a mesh) to approximate the solution of equations on a computer.
- Arbitrary Lagrangian-Eulerian (ALE) approach: a way to let the mesh move with the interface while the fluid is still computed on it.
- Convergence rate: how quickly the numerical error shrinks as the mesh gets finer; "optimal" means it matches the best rate the method's polynomial degree allows.
- Monolithic scheme: fluid, structure and mesh are solved together in one system rather than alternately.
- Sobolev norms (H^1, L^2, L^infinity in time): standard ways of measuring the size of errors in velocity, displacement and pressure. · level: research-level

<details><summary>Original abstract</summary>

The convergence of arbitrary Lagrangian-Eulerian (ALE) finite element methods for fluid-structure interaction (FSI) problems with a solution-driven moving interface is studied in this paper. In addition to the finite element approximation errors, the geometric approximation errors due to the unknown interface motion and mesh evolution are considered as well within the ALE frame. By adding an initial correction term to the numerical scheme, the optimal convergence rates of fluid velocity, structural displacement and ALE mesh motion in L^\infty(0,T;H^1) norm, as well as of pressure in L^\infty(0,T;L^2) norm, are proved for a fully discrete, monolithic P_k-P_{k-1}-P_k finite element method with k>=2 which tracks the unknown moving interface using the ALE approach. Numerical experiments in two dimensions are presented to support the theoretical error analysis.

</details>

## Logic and foundations

### [From Ecumenical Proof Theory to Automation: A Tribute to Luiz Carlos Pereira](https://arxiv.org/abs/2612.18575)
*Elaine Pimentel, Carlos Olarte, Joaquim Waddington et al.* · `cs.LO` · arXiv:2612.18575v1 · relevance 0.11

- **In one sentence**: A proof-theoretic framework that unifies classical and intuitionistic logic in one system, building on Prawitz's 2015 work, with a recovered 1990s-era idea by Krauss, polarity-based calculi, modal extensions, comparison with Barroso-Nascimento's ECI, and a lightweight ecumenical proof assistant.</one_liner>
<parameter name="plain">Logicians have long argued about whether the classical rules of reasoning (such as "every statement is either true or false") or the stricter intuitionistic rules (which demand a constructive proof) are the right ones. This paper tries to hold both in a single system, so that classical and constructive reasoning can sit side by side and be compared. It collects a decade of related work, recovers unpublished ideas by Krauss, and describes a small software tool for experimenting with such mixed systems.
- **Why it matters**: It matters to specialists in proof theory and logic who want a single setting for classical and constructive reasoning, and the software aspect may help make these systems usable in automated reasoning. The text does not show how far the framework has been adopted or tested beyond the authors' own library, so its wider impact is uncertain.
- **Background needed**: - Classical logic accepts rules like "not not-A implies A"; intuitionistic logic rejects some of these unless a constructive proof is given.
- Natural deduction and sequent calculi are two standard formal styles for writing logical proofs.
- Proof theory studies the structure of proofs themselves, not just which statements are true.
- Kripke semantics is a standard way of giving meaning to logics, often used for modal logics (logics of necessity and possibility).
- Glivenko-type results relate classical provability of a statement to intuitionistic provability of its double negation.
- A proof assistant is a computer program that checks formal proofs. · level: research-level

<details><summary>Original abstract</summary>

This paper develops an ecumenical proof-theoretic framework unifying classical and intuitionistic logics within a single system. Building on Prawitz's 2015 seminal work, we consolidate a decade of work on natural deduction, sequent calculi, pure and harmonic systems, semantics, and Glivenko-type results. A key contribution is the recovery and formalisation of unpublished work by Krauss, which anticipates modern ecumenical ideas by distinguishing constructive from non-constructive reasoning. We present a unified library including Prawitz-style systems, polarity-based calculi ensuring non-collapse, modal extensions via Kripke semantics, and a comparison with alternative approaches such as Barroso-Nascimento's system $\ECI$. Finally, we introduce a lightweight ecumenical proof assistant, supporting experimentation with mixed logical systems and connecting proof-theoretic foundations with practical automation.

</details>

### [Lindel\"of Spaces of Baire-One Functions: Luzin Sets and Independence](https://arxiv.org/abs/2612.18942)
*Alexander V. Osipov, Evgenii Reznichenko* · `math.GN` · arXiv:2612.18942v1 · relevance 0.09

- **In one sentence**: The paper studies when the space of Baire-one functions on an uncountable separable metrizable space is Lindelöf, showing this is independent of ZFC, with Borel's conjecture giving one direction and Luzin sets, diamond, and Cohen extensions giving the other.
- **In plain words**: The paper is about a question in set theory: for certain infinite spaces of points, does a particular "every open covering can be trimmed to a countable one" property hold for the space of Baire-one functions (a class of functions built in a controlled way from limits of continuous ones)? The authors show the answer cannot be settled by the standard axioms of mathematics alone. Under Borel's conjecture the property fails, while under other set-theoretic assumptions, such as Jensen's diamond or in certain Cohen extensions, examples exist where even a countable power of this space has the property.
- **Why it matters**: It settles, in one direction, a question about whether a topological property passes from a space to its function spaces, and shows the answer depends on the set-theoretic background. The text does not indicate applications beyond set-theoretic topology.
- **Background needed**: - Separable metrizable space: a space like the real line, with a countable dense set of points and a notion of distance.
- Baire-one function: a function that is a pointwise limit of continuous functions.
- Pointwise convergence topology: a way of saying functions are close when their values are close at each point.
- Lindelöf property: every open covering has a countable subcovering.
- ZFC: the standard axioms of set theory (with the axiom of choice); "independent of ZFC" means neither provable nor refutable from them.
- Borel's conjecture, Rothberger property, Luzin set, Jensen's diamond, Cohen extension: set-theoretic principles and constructions that are the tools used in the argument. · level: research-level

<details><summary>Original abstract</summary>

For a separable metrizable space $X$, let $B_1(X)$ be the space of real-valued Baire-one functions with the topology of pointwise convergence. We show that the existence of an uncountable separable metrizable space $X$ with Lindel\"of $B_1(X)$ is independent of ZFC. The negative direction follows from Borel's conjecture, since we prove that Lindel\"ofness of $B_1(X)$ implies the Rothberger property of $X$. On the positive side, we show that for every Luzin set $X$ and metrizable $Y$, the space $B_1(X,Y)$ is an $F_{\sigma\delta}$-subset of $Y^X$, and is $K_{\sigma\delta}$ when $Y$ is compact. For dense Luzin sets with no nonempty countable open subsets, we characterize Lindel\"ofness through reflection properties of compact sets of colorings and their countable projections. These properties yield examples under Jensen's diamond and in Cohen extensions for which even $B_1(X)^\omega$ is Lindel\"of.

</details>

## Mathematical physics

### [Universal Properties of the Flag of a Unitarily Invariant Ensemble of Random Matrices](https://arxiv.org/abs/2612.18334)
*A. S. Il'yn, A. V. Kopyev, V. A. Sirota et al.* · `math-ph` · arXiv:2612.18334v1 · relevance 0.12

- **In one sentence**: For a general unitarily invariant random complex matrix ensemble, the expectation of a particular power-law combination of leading principal minors of the Gram matrix (the "flag") is shown to be a symmetric function of the exponents, with stochastic identities derived from this.
- **In plain words**: The paper studies random grids of numbers (random matrices) and a set of nested determinant-like quantities taken from their upper-left corners, called the flag. It shows that the average of one special combination of these quantities does not change if the exponents are swapped around, which is a symmetry. The authors prove this by reducing the problem to a simple two-dimensional rotation and then evaluating integrals over rotations.
- **Why it matters**: The results are exact identities that hold for any random matrix model with unitary invariance, not just a specific one, which is the sort of general statement mathematical physicists look for. The abstract suggests possible uses in quantum tomography (reconstructing quantum states from measurements) and in statistics of complex quantum systems, but the text does not show how these applications would work.
- **Background needed**: - Random matrix: a matrix whose entries are random numbers; here complex-valued.
- Unitarily invariant ensemble: a random matrix distribution that looks the same after any unitary rotation (a rotation in complex space that preserves lengths).
- Gram matrix: a matrix built from inner products of a set of vectors; it is always positive semidefinite.
- Leading principal minor: the determinant of the top-left k-by-k block of a matrix; the flag is the sequence of these for k = 1, 2, ...
- Power-law combination with exponents: a product of these minors raised to chosen powers.
- Symmetric function: a function unchanged when its arguments are permuted.
- Haar measure: the uniform way of averaging over the unitary group; integrals over it are the main computational tool.
- Stochastic identity: an equality that holds in expectation over the randomness. · level: research-level

<details><summary>Original abstract</summary>

We consider the properties of correlators constructed from the set of leading principal minors of a random Gram matrix (the flag) for an arbitrary unitarily invariant ensemble (UIE). It is shown that the mathematical expectation of a certain special power-law combination of the flag elements is a symmetric function of the exponents. The proof is based on a reduction to the action of $U(2)$ in two-dimensional subspaces, factorization of the flag elements, and evaluation of integrals over the Haar measure. As a consequence, nontrivial stochastic identities valid for the flag elements of an arbitrary UIE of complex matrices are obtained. These results may find application in quantum tomography and in the statistical theory of complex quantum systems.

</details>

### [Real Spectral Theory](https://arxiv.org/abs/2612.18336)
*Arkadiusz jadczyk* · `math.FA` · arXiv:2612.18336v1 · relevance 0.09

- **In one sentence**: A self-contained proof of the spectral theorem for bounded self-adjoint operators that works unchanged in both real and complex Hilbert spaces, built on the Lusternik–Sobolev elementary route via square roots and kernels, with measure-theoretic steps deferred to the literature.
- **In plain words**: Mathematicians have a central result, the spectral theorem, which says that certain symmetric transformations of space can be broken into simple pieces, each acting by stretching along one direction. This paper rewrites that theorem so it works the same way over the real numbers as over the complex numbers, without the usual detour through complex numbers or through a heavier algebra theory. It does this by building the tools step by step, starting from square roots of positive operators.
- **Why it matters**: The text is a expository and methodological account rather than a report of new results, so its value lies in offering an elementary, self-contained route through the theorem. It may interest readers who teach the subject or who work in settings where only real numbers are natural; the text does not claim wider consequences.
- **Background needed**: - Hilbert space: a complete space with an inner product (a generalised notion of Euclidean space, possibly infinite-dimensional).
- Bounded linear operator: a linear map on such a space that does not stretch vectors without limit.
- Self-adjoint operator: an operator equal to its own adjoint (the infinite-dimensional analogue of a symmetric matrix).
- Spectrum: the set of values λ for which A − λI fails to be invertible; roughly, the "characteristic stretch factors."
- Spectral theorem: the statement that a self-adjoint operator can be represented through a resolution of the identity (a family of projections indexed by real numbers).
- Functional calculus: a way of applying functions such as square roots or polynomials to an operator.
- Antilinear operator: a map that is linear except it conjugates scalars, relevant in the complex case. · level: research-level

<details><summary>Original abstract</summary>

We give a self-contained account of the spectral theorem for bounded self-adjoint operators that holds, with the same proofs, in real and in complex Hilbert spaces. Neither complexification nor Gelfand theory is used. Following the elementary route of Lusternik and Sobolev, we first construct the positive square root of a positive operator from the binomial series, derive from it the polar decomposition and the positive and negative parts of a self-adjoint operator, and define the resolution of the identity directly from the kernels of the positive parts of $A-\lambda I$. The polynomial and continuous functional calculus, the relation between the spectrum and the resolution of the identity, spectral integrals, the spectral measure and the Borel functional calculus follow; for the measure-theoretic steps we state the results and refer to the literature. In the complex case all commutation statements hold for antilinear as well as for linear operators. Two appendices show that the completion of a real pre-Hilbert space is its dual, and prove the Cauchy product theorem in Banach algebras.

</details>

## Optimization and control

### [Dual-Ascent Dynamics for Optimal Transport: Continuum Limits and Convergence Rates](https://arxiv.org/abs/2612.18090)
*Likhit Ganedi, Hicham Kouhkouh* · `math.OC` · arXiv:2612.18090v1 · relevance 0.19

- **In one sentence**: The paper analyzes a regularized dual-ascent flow for Kantorovich optimal transport, proving a discrete-to-continuum limit, long-time convergence of the induced transport maps, and logarithmic (and, for power costs with annealing, algebraic) rates via a dual-energy-gap stability estimate.
- **In plain words**: The paper studies a method for finding the cheapest way to move one pile of material into another shape, a problem called optimal transport. The method adjusts a set of hidden "price" values step by step, and the authors smooth the update rule so the dynamics are well behaved while keeping the underlying problem the same. They show that the smoothed process settles toward the best transport plan over time, and they give how fast the error shrinks, even when the best map has jumps.
- **Why it matters**: Dual-ascent methods are used in computational optimal transport and work well in practice, but the text says they lacked a complete convergence theory; this paper aims to supply one. The connection to wider fields such as machine learning or control is not spelled out in the text, so its reach beyond this area is unclear.
- **Background needed**: - Optimal transport: finding the lowest-cost way to rearrange one distribution of mass into another.
- Kantorovich dual: an equivalent formulation using two "potential" functions whose sum stays below the cost; maximizing it gives the transport cost.
- Dual ascent: an iterative method that repeatedly improves the dual variables to climb toward the optimum.
- Mollification (smoothing): replacing sharp functions with slightly blurred versions, controlled by a scale parameter.
- c-transform: a standard operation that pairs the two dual potentials so each is the best match for the other.
- Discrete-to-continuum limit: showing that a finite-step algorithm approaches a continuous-time flow as the step size shrinks.
- Convergence rate: how quickly the error falls over time; logarithmic is slower than algebraic. · level: research-level

<details><summary>Original abstract</summary>

We study a regularized dual-ascent evolution driven by the measure-valued first variation of the Kantorovich dual energy. The regularization alters only the dynamics leaving the Kantorovich problem unchanged. We prove a discrete-to-continuum limit and characterize the limiting dynamics, including a restoration defect generated by the double $c$-transform. For every fixed mollification scale, we show that the transport maps generated by the dynamics converge in the long-time limit to the optimal transport maps. Our convergence results hold without a priori Hessian bounds and even when the optimal map is discontinuous. Assuming only upper bounds on the densities, we also prove a stability estimate that controls transport-map errors by the dual energy gap for general costs. This yields a logarithmic convergence rate independent of the mollification scale. For power costs, an annealing schedule for the scale improves this to an algebraic rate. Our analysis is motivated by dual-ascent methods for computational optimal transport, which perform remarkably well in practice, but lack a complete convergence theory. The general discrete-to-continuum framework provides an analytical foundation for understanding such methods and designing new dual-ascent schemes.

</details>

### [Limits of Laguerre graph Laplacians and transport derivatives](https://arxiv.org/abs/2612.18578)
*Th\'eo Lavier, Liam Llamazares-Elias* · `math.OC` · arXiv:2612.18578v1 · relevance 0.16

- **In one sentence**: The paper proves that graph Laplacians arising from semi-discrete optimal transport on Laguerre cells converge, in regular and separated-target settings, to continuum Monge–Ampère operators and their parameter derivatives, with an interface term appearing in the separated case.
- **In plain words**: The paper studies a way of moving a continuous pile of material onto a finite set of target points at the least total cost, and how the mathematical "stiffness" matrix of that problem behaves when the targets become dense. It shows that the discrete matrices and their eigenvalues settle toward the matching continuum object, and that sensitivity to changes in the target densities also converges. When the target splits into separate pieces, an extra boundary term shows up in the limit, and the authors test the theory on a 2D gravity-type Monge–Ampère example.
- **Why it matters**: The results give a rigorous bridge between discrete computations of optimal transport and the continuum equations they approximate, which matters for numerical methods and inverse problems that differentiate through the transport map. The text does not state specific applications beyond the 2D Monge–Ampère gravity experiments, so wider impact is unclear from this excerpt alone.
- **Background needed**: - Optimal transport: the cheapest way to rearrange one distribution of mass into another; here the target is a finite set of points.
- Semi-discrete transport: source is continuous, target is discrete; the source splits into "Laguerre cells", regions assigned to each target point.
- Kantorovich functional: the cost function whose minimiser gives the transport plan.
- Graph Laplacian: a matrix encoding how neighbouring cells interact; its eigenvalues describe its spectrum.
- Monge–Ampère equation: a nonlinear PDE that describes optimal transport maps; its linearisation gives a Neumann-type operator.
- Convergence in L^2: a notion of functions getting close in average squared error.
- Mass-normalised: rescaling so the matrix does not depend on total mass. · level: research-level

<details><summary>Original abstract</summary>

In semi-discrete optimal transport, the negative Hessian of the Kantorovich functional is a weighted graph Laplacian on the Laguerre cells. For regular limiting transport, solutions and spectra of the mass-normalised Laplacian converge to those of the linearised Monge--Amp\`ere Neumann operator as the discrete targets converge. For $C^1$ families of target densities, the limiting potential is $C^1$ into $L^2$, and the discrete parameter derivatives of potentials and averaged observations converge to their continuum limits. For transport onto separated target components, the limit energy gains an interface term weighted by the source density divided by the jump size. Experiments in 2D Monge--Amp\`ere gravity illustrate the theory.

</details>

## Statistics theory

### [Population Gradient Equilibrium under Distribution Drift](https://arxiv.org/abs/2612.17612)
*Jiawei Ge, Ryan J. Tibshirani* · `stat.ML` · arXiv:2612.17612v1 · relevance 0.09

- **In one sentence**: The paper studies deployment-time population gradient equilibrium under distribution drift, comparing checkpoint sampling from constant-step online gradient descent with rolling-window batch refitting, with exact decompositions, restorativity conditions for logistic, quantile and squared losses, and a memory-adaptation tradeoff evaluated on conformal prediction and group debiasing.
- **In plain words**: A model is often trained on past data and then used on new data whose patterns have shifted over time. This paper asks whether a model chosen in a particular way keeps its average errors balanced (no systematic bias) when it is actually used on the next observation. It compares two ways of choosing the model: picking one point from the path of a simple step-by-step learning procedure, and refitting on a recent window of data.
- **Why it matters**: Balance over past data does not guarantee accurate predictions for the next step once the data drift, so this work addresses a practical gap for models used in changing conditions. The text reports experiments on conformal prediction and group debiasing, but the broader significance beyond these settings is not established in the text.
- **Background needed**: - Gradient: the direction and size of the error signal a model uses to improve; "zero average gradient" means errors are balanced on average.
- Online gradient descent: updating a model one observation at a time with a fixed step size, producing a trajectory of iterates.
- Distribution drift: the underlying data pattern changes over time, so past data may not match the future.
- Loss functions: logistic, quantile and squared losses are standard ways of scoring prediction errors.
- Calibration and bias: whether predicted probabilities or averages match observed outcomes.
- Generalized linear models: a broad family of simple statistical models (e.g., linear and logistic regression).
- Conformal prediction: a method for producing prediction sets with coverage guarantees.
- Rolling window: refitting a model using only the most recent block of data. · level: research-level

<details><summary>Original abstract</summary>

Gradient equilibrium means that the average loss gradient along an online sequence converges to zero, yielding interpretable guarantees on bias and calibration. However, balance over past observations need not translate into accurate predictions at the next time step. Distribution drift can leave a predictor systematically biased or miscalibrated when it is deployed. We study two routes to deployment-time population gradient equilibrium. One route draws an iterate from a trajectory of constant-step online gradient descent (GD), a procedure we call GD checkpoint sampling. The other, rolling batch optimization, fits a model on a recent window of observations. We evaluate both methods on the next observation, which may depend on the training history. For checkpoint sampling, an exact finite-time identity separates the expected deployment gradient into an endpoint term, measuring net movement of the online iterates, and a mismatch term, comparing the fields driving the updates with the deployment time field. We propose weak and strong population restorative conditions that control the endpoint contribution and give sufficient conditions for strong restorativity under logistic, quantile, and squared losses. The rolling batch identity separates the empirical residual, an estimation term, and field mismatch. We bound the estimation term under temporal dependence and derive exact mismatch formulas for both deployment rules under all three losses. For canonical generalized linear models, averaging checkpoint means preserves the residual moments without checkpoint randomization and does not increase loss when the loss is convex in the predicted mean. Experiments on conformal prediction and group debiasing characterize the memory--adaptation tradeoff, show that gradient balance and prediction risk can favor different choices, and illustrate loss reduction through mean averaging.

</details>

### [Direct and Indirect Effects of Stochastic Interventions under Unmeasured Confounding](https://arxiv.org/abs/2612.18353)
*Yang Bai, Baoluo Sun, Yifan Cui* · `stat.ME` · arXiv:2612.18353v1 · relevance 0.06

- **In one sentence**: Proximal (proxy-based) identification, estimation and semiparametric efficiency theory for total, direct and indirect effects of stochastic, continuous-dose interventions under unmeasured treatment, mediator and outcome confounding, with cross-fitted debiased machine learning estimators.
- **In plain words**: The paper studies how to measure the effect of changing a continuous treatment, such as a dose, when some factors that affect both treatment and outcome cannot be observed. It splits the overall effect into a part that goes directly to the outcome and a part that travels through a mediator, and uses observed proxy variables standing in for the hidden factors to recover these effects. The authors derive estimators and show they behave well at the usual root-n rate, including in cases where the nuisance estimates converge more slowly than usual.
- **Why it matters**: Many real policy and program questions involve continuous doses and hidden confounding, so a method that can separate direct and indirect routes while allowing unmeasured confounding is potentially useful. The text does not show empirical impact beyond simulations and one Job Corps data illustration, so its practical reach is still to be judged.
- **Background needed**: - Causal inference: total effect versus direct and indirect (mediated) effects.
- Unmeasured confounding: hidden variables that affect both treatment and outcome, biasing naive comparisons.
- Proximal causal inference: using observed proxy variables ("bridge" functions) to recover effects despite hidden confounders.
- Stochastic interventions: policies that assign treatment randomly or as a modified function of the natural treatment level, rather than fixed doses.
- Semiparametric efficiency and influence functions: the benchmark for the most precise estimator possible in a model with infinite-dimensional nuisance parts.
- Doubly robust and debiased machine learning estimators: estimators that remain consistent if one of two nuisance models is correct and use sample splitting (cross-fitting) to control overfitting.
- Minimax estimation and convergence rates: the best achievable accuracy for estimating unknown functions. · level: research-level

<details><summary>Original abstract</summary>

Stochastic interventions offer a flexible framework for evaluating changes in continuous treatment assignment, but unmeasured confounding complicates identifying their total, direct, and indirect effects. We develop proximal frameworks for population intervention effects and their mediation decompositions under stochastic treatment policies that may depend on the natural treatment and baseline covariates. This policy class includes deterministic modified treatment policies, randomized modifications, and uniform dose assignment targeting the average of the dose-response curve over a prespecified interval. Our frameworks accommodate unmeasured confounding of the treatment-outcome, treatment-mediator, and mediator-outcome relationships through observed confounding proxies. Under suitable identifying assumptions, we establish outcome regression, weighting, and doubly robust identification representations under bridge-existence conditions, without imposing completeness or uniqueness of bridge solutions. Furthermore, we derive influence functions and establish sufficient conditions for semiparametric efficiency. We construct cross-fitted proximal debiased machine learning estimators and establish joint $\sqrt{n}$-consistency and asymptotic normality for the total, direct, and indirect effects under projected product-rate conditions. These conditions can hold even when both bridge estimators converge at rates slower than $n^{-1/4}$. We develop regularized minimax bridge estimation and provide sufficient source conditions for the required convergence rates. We evaluate our estimators in simulations and illustrate their use with Job Corps data.

</details>

## Statistical methods and applications

### [Deep Learning and Causal Inference in Preclinical Drug Discovery: From Prediction to Causal Evidence](https://arxiv.org/abs/2612.17861)
*Siddhesh Kulkarni, Carter Allen, Miles Xi et al.* · `stat.ME` · arXiv:2612.17861v1 · relevance 0.16

- **In one sentence**: A critical narrative review arguing that deep learning predictions in preclinical drug discovery should be separated from causal claims, and proposing an estimand-first framework (state the causal question first, then design, assumptions, comparisons and validation) built on an illustrative, non-systematic sample of eight studies.
- **In plain words**: This paper is a review about using artificial intelligence (deep learning) in early drug research, such as predicting how cells or animals will respond to a drug. Its central point is that a model that predicts well does not thereby show that a drug causes the effect. The authors describe a step-by-step framework for stating the exact question first and then checking whether the experiments and model comparisons can actually answer it.
- **Why it matters**: Drug discovery teams increasingly rely on AI predictions to choose experiments, so confusing prediction with cause can lead to costly wrong decisions. The paper connects machine learning, causal inference and laboratory perturbation experiments, though its evidence base is a small illustrative sample rather than a systematic review, so its conclusions are best read as a perspective.
- **Background needed**: - Prediction vs. causation: forecasting an outcome is different from knowing what would happen if you intervened (e.g., giving a drug).
- Deep learning: neural-network models that learn patterns from large datasets.
- Estimand: a precisely defined quantity a study aims to measure, such as the average effect of a dose.
- Identification assumptions: conditions that must hold for a causal effect to be inferred from data.
- Single-cell perturbation experiments: lab tests that apply a treatment or gene change to individual cells and measure the result.
- Dose-response modeling: describing how the size of an effect changes with the amount of a drug.
- Biological knowledge graphs: networks linking genes, proteins, drugs and diseases.
- Narrative review: a broad, expert-driven summary, not a systematic search with formal scoring. · level: intermediate

<details><summary>Original abstract</summary>

Introduction: Deep learning is increasingly used in preclinical research, yet predicting a phenotype, forecasting a perturbation response, estimating an intervention effect, and identifying a biological mechanism are distinct scientific tasks. Areas covered: This critical narrative review introduces causal inference concepts and examines deep learning, causal representations, single-cell perturbation experiments, dose-response modeling, and biological knowledge graphs. An illustrative purposive assessment of eight studies and methodological benchmarks informs an estimand-first framework linking scientific questions, experimental design, identification assumptions, model comparisons, and validation. The evidence sample is not a systematic literature search or a validated scoring instrument. Expert opinion: Deep learning can support nonlinear modeling and prediction across biological contexts, but predictive performance does not establish causal identification. Model choice should depend on the intended experimental decision, credible alternatives, and evidence appropriate to the claim. Independent biological validation, uncertainty assessment, and prospective comparisons of model-guided interventions are priorities for translating predictive advances into reliable preclinical decisions.

</details>

### [SPIFFY-MCMC: Speed-Partitioned InFerence with Fidelity laYers for MCMC](https://arxiv.org/abs/2612.17898)
*Haoyu Sang, Harini Venkatesan, Christian R. Shelton et al.* · `cs.AI` · arXiv:2612.17898v1 · relevance 0.14

- **In one sentence**: SPIFFY-MCMC combines multi-fidelity approximations with fast-slow variable partitioning in MCMC sampling, and the paper reports empirical gains on Gaussian process regression, cosmology, and seismology problems along with convergence-rate and cost-optimal oversampling results.
- **In plain words**: Scientists often need to estimate unknown quantities from messy data, and a common tool is a random-walk style sampler (MCMC) that explores the range of plausible answers. This paper proposes a sampler that speeds this up in two ways: it uses cheap, rough versions of an expensive model, and it updates the parts of the problem that are quick to recompute more often than the slow parts. The authors report that the combined method beats each of the two speed-up approaches alone on test problems in Gaussian process regression, cosmology, and seismology.
- **Why it matters**: Faster sampling matters wherever a single model evaluation is costly, such as simulations in astronomy and geophysics. The text reports both experiments and theoretical guarantees, but it does not give the size of the speed-ups, so the practical scale of the benefit is unclear from this summary alone.
- **Background needed**: - MCMC (Markov chain Monte Carlo): a method that generates random samples from a probability distribution by taking a guided random walk through the space of possible parameter values.
- Forward model: the computer model that maps parameter values to predicted data; running it is often the expensive step.
- Multi-fidelity methods: use cheaper, less accurate approximations of the forward model to explore more quickly, then correct with the accurate model.
- Fast-slow partitioning: splitting parameters into groups, where updating some (e.g., nuisance parameters that do not require running the forward model) costs much less than others.
- Gaussian process regression: a flexible statistical method for fitting smooth functions to data, used here as a test case.
- Convergence rate and oversampling schedule: how quickly the sampler's output approaches the target distribution, and how many cheap updates to do per expensive one. · level: research-level

<details><summary>Original abstract</summary>

Markov chain Monte Carlo (MCMC) methods are widely used to draw samples from complex probability distributions when direct analytical solutions are infeasible. Multi-fidelity MCMC methods accelerate inference by exploiting cheap, low fidelity approximations to more quickly explore the sample space. Fast-slow methods accelerate inference by partitioning variables into slow and fast sets, exploiting the fact that updates to the fast parameters are computationally faster. Treating both fidelity levels and fast-slow parameters as exploitable resources, we introduce SPIFFY-MCMC, which gets the best of both worlds: It inherits the mixing gains of multi-fidelity approximation while also exploiting the low marginal cost of forward-model-free nuisance parameters. Experimental results show that SPIFFY-MCMC outperforms both of these approaches across Gaussian process regression and two different scientific domains: cosmology and seismology. We also prove rigorous theoretical guarantees including convergence rates and a cost-optimal oversampling schedule that motivates the power-law used in practice.

</details>

## AI industry news

### [Claude users’ biggest request is AI safety](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/)
*Anthony Ha* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: Anthropic reports results from a survey of 490,074 users of its Claude chatbot and Claude Code tools about how AI has affected their lives and what they want from the company, with AI safety as the top stated request.
- **In plain words**: The AI company Anthropic asked about half a million people who use its Claude chatbot and coding tool how AI has changed their lives and what they want the company to do. According to the headline, the most common request was AI safety. The text provided is only a short summary, so the details of the questions and how the answers were tallied are not available here.
- **Why it matters**: It offers a rare look at what a large group of real users want from an AI company, which bears on how such firms set priorities. Because the source is a company-run survey and the article gives little detail, its representativeness and the meaning of "safety" to respondents are unclear.
- **Background needed**: - Claude is a family of AI chatbots and assistants made by Anthropic.
- Claude Code is a version of the tool aimed at writing and editing software.
- "AI safety" is a broad term covering efforts to keep AI systems from causing harm, including misuse, errors, and unintended behavior.
- A survey of users reflects the opinions of people who already use the product, not the general public.
- The article is a short news summary; the full survey design was not included in the text. · level: introductory

<details><summary>Original abstract</summary>

Anthropic asked 490,074 Claude and Claude Code users about how AI has affected their lives and what they want from the company.

</details>

### [In 2027, Apple could launch smart glasses and so many iPhones](https://techcrunch.com/2026/12/13/next-year-apple-could-launch-smart-glasses-and-so-many-iphones/)
*Anthony Ha* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: A news piece reporting that Apple is expected to release a range of new products, including smart glasses and several iPhone models, around 2027, the iPhone's 20th anniversary.
- **In plain words**: This article is about Apple's plans for 2027, the year the iPhone turns 20. It says Apple will mark the anniversary with a large batch of new products, and that smart glasses and multiple iPhones could be among them. The text is only a single short summary, so it gives no details on specific models, prices, or dates.
- **Why it matters**: Apple's product launches shape the wider consumer electronics market and the AI features that come with new devices. Because the source is one brief line with no supporting detail, treat the claim as a forecast of what may happen rather than a confirmed plan.
- **Background needed**: - The iPhone was first released in 2007, so 2027 marks its 20th anniversary.
- Smart glasses are wearable displays or cameras worn like eyeglasses, often linked to a phone.
- Companies usually reveal product launches through events and official announcements, and early reports are often speculative.
- This item is a news summary, not a research paper, and the text provided is very thin. · level: introductory

<details><summary>Original abstract</summary>

Apple will mark the 20-year anniversary of the iPhone with a barrage of new products.

</details>

### [Google may have paused its work with data labeling startup Mercor](https://techcrunch.com/2026/12/12/google-may-have-paused-its-work-with-data-labeling-startup-mercor/)
*Anthony Ha* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.05

- **In one sentence**: A short news item reports that Google may have paused its work with data-labeling startup Mercor, and says this is apparently unrelated to accusations about Mercor's business in China.
- **In plain words**: This is a brief report that Google may have stopped working with Mercor, a company that supplies people to label and check data used to train AI systems. The article says the pause seems to have nothing to do with accusations about Mercor's business in China. The text is very short, so it gives no reasons, no figures, and no confirmation from either company.
- **Why it matters**: Companies that supply training data are a key, and fairly hidden, part of the AI industry, so a change in a big customer relationship can matter to how those firms operate. Because the article is so thin and says "may have," the story is best treated as an unconfirmed lead rather than a settled fact.
- **Background needed**: - Data labeling: people tag or rate examples (text, images, answers) so AI models can learn from them.
- Data-labeling vendors: outside firms, often contractors, that do this work for large AI and tech companies.
- Mercor: a startup in this space; the article mentions accusations about its China business but gives no details of them.
- "Ostensibly unrelated": the article says the reason for the possible pause appears to lie elsewhere than those China accusations, and it does not say what that reason is.
- The source text is only a few sentences, so it cannot show the scope, duration, or cause of any pause. · level: introductory

<details><summary>Original abstract</summary>

The news is ostensibly unrelated to accusations about Mercor's business in China.

</details>

### [Google engineer resigns over ‘reckless pace of AI development’](https://techcrunch.com/2026/12/10/google-engineer-resigns-over-reckless-pace-of-ai-development/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.04

- **In one sentence**: A news item reporting that Google engineer Jeff Klingner, who spent 14 years at the company, publicly resigned, citing Google's change in stance on building AI weapons and what he called the "reckless pace of AI development."
- **In plain words**: This is a short news item about an engineer leaving Google after 14 years. He says he quit in public protest over two things: the company moving away from its earlier position on building AI for weapons, and what he describes as a reckless speed of AI development. The text gives his stated reasons only; it does not include Google's response or further detail.
- **Why it matters**: It shows an individual employee voicing ethical objections to how a major AI company is setting its policies, which bears on wider debates about military use of AI and how fast companies release it. The text is too brief to show how widely shared these views are or what effect the resignation may have.
- **Background needed**: - Jeff Klingner: a Google engineer, per the article, with 14 years at the firm.
- Google's stance on AI weapons: the article says the company broke with an earlier position on this, but the text does not spell out what that position was or how it changed.
- "Reckless pace of AI development": the phrase is the resigning engineer's criticism of how quickly AI is being built and released.
- Public resignation: leaving a job while publicly stating reasons, often to draw attention to a concern.
- The article is thin: it gives one person's account and no company statement, dates, or details of the policy change. · level: introductory

<details><summary>Original abstract</summary>

After 14 years at Google, engineer Jeff Klingner has publicly resigned over the firm's break with its stance on building AI weapons and its "reckless pace of AI development."

</details>

### [Sex, drugs, and security clearances: The trouble with nationalizing AI](https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.04

- **In one sentence**: A news piece reporting that U.S. officials are considering "soft nationalization" of frontier AI work, and that security-clearance rules (covering foreign citizenship, drug use, and unconventional lifestyles) could complicate staffing for some top AI researchers.
- **In plain words**: The article is about a possible plan where the U.S. government would take a closer, more direct role in advanced AI work, without fully taking the companies over. The problem it raises is that the people who build the most advanced AI are often hard to cleared for secret government work, because of things like having foreign citizenship, past drug use, or an unconventional personal life.
- **Why it matters**: If the government wants to work closely with the researchers who build frontier AI, the security screening process could decide who is able to take part. The text does not give details of any final policy, so how much this changes in practice is unclear.</background>
<parameter name="background">- "Nationalization" means government ownership or direct control; "soft nationalization" is a looser idea, and the article does not spell out its exact form.
- A security clearance is an approval that lets someone see classified government information; it involves background checks.
- "Frontier AI" refers to the most advanced, cutting-edge AI systems and the researchers who build them.
- The article is a short news summary based only on its headline and opening paragraph; it gives no official documents, quotes, or numbers.
- **Background needed**:  · level: introductory

<details><summary>Original abstract</summary>

U.S. officials are exploring “soft nationalization” of AI, but foreign citizenship, drug use, and unconventional lifestyles could complicate security clearances for some of Silicon Valley’s most sought-after frontier AI researchers.

</details>

## Model architectures and training

### [Starved by Attention: Mitigating Silent Expert Death in Sparse MoEs via Transient Language-Modeling Auxiliary Loss](https://arxiv.org/abs/2612.17604)
*Hongye Jin, Linwei Li, Xiaotian Han et al.* · `cs.LG` · arXiv:2612.17604v1 · relevance 0.33

- **In one sentence**: The paper identifies "silent expert death," where lower layers of a sparse mixture-of-experts language model lose use of their routed expert banks during pretraining without visible loss-curve warning, and proposes LLAL, a temporary next-token prediction auxiliary loss on the first MoE layer that is removed after early training.
- **In plain words**: Large language models can be built from many small "expert" sub-networks, and a router picks which ones handle each piece of text. The authors report that during training, some early-layer experts can quietly stop being useful even though the overall training loss looks normal and routing looks balanced. Their fix is a short-lived extra training signal, applied only at the start of training and then switched off, which they report helps both efficiency and downstream accuracy.
- **Why it matters**: If the reported effect holds, it points to a training failure that standard loss curves and load-balance checks would miss, which matters for anyone training large sparse models. The text does not say how widely the problem occurs across other setups, so its generality is unclear.
- **Background needed**: - Mixture-of-experts (MoE): a model made of many expert sub-networks, where a router sends each token to only a few of them.
- Routed experts: the expert sub-networks chosen by the router for each token.
- Pretraining: the large initial training run on raw text, before any task-specific tuning.
- Auxiliary loss: an extra training objective added alongside the main one to steer learning.
- Next-token prediction: training the model to guess the next word, the standard language-modeling objective.
- Pre-Norm and gradient dilution: a normalization layout in transformers that can shrink the learning signal reaching earlier layers.
- Attention: the mechanism letting tokens look at other tokens in the sequence; "attention starvation" refers to early layers getting too little useful attention signal.
- Load balance: whether tokens are spread evenly across experts rather than piling onto a few.
- FLOPs: floating-point operations, a measure of computation cost. · level: research-level
- Matched keywords: attention, scaling law, pretraining

<details><summary>Original abstract</summary>

Sparse mixture-of-experts (MoE) language models can lose functional use of entire lower-layer routed-expert banks during pretraining behind smooth loss curves and balanced steady-state routing---a failure mode we call silent expert death. Observing that these collapsed early layers receive severely weakened learning signals after a brief initial window, we introduce Language Modeling Loss as an Auxiliary Loss (LLAL), which attaches a temporary next-token prediction loss---reusing the primary output head---to the first MoE layer at the start of training and removes it entirely thereafter. Adding less than 0.4% extra training FLOPs at scale and zero permanent parameters or inference cost, LLAL yields a $1.20\times$ improvement in computation efficiency according to our fitted scaling law, consistently improves downstream accuracy up to 180B parameters, and also significantly improves router load balance without targeting routing directly. We trace both silent expert death and LLAL's effectiveness to attention starvation coupled with Pre-Norm gradient dilution---a mechanism confirmed by sublayer gradient dissections and temporary narrow sliding-window attention probes.

</details>

### [Gordian: Cutting the Knot to Upcycle Transformers into Position-Free Long-Context Hybrids](https://arxiv.org/abs/2612.18111)
*Vansh Bhatia, Mehdi Rezagholizadeh, Aref Jafari et al.* · `cs.CL` · arXiv:2612.18111v1 · relevance 0.29

- **In one sentence**: Gordian removes rotary position embeddings (RoPE) from a pretrained transformer while upcycling it into a hybrid with linear-attention or state-space layers, and adds a training-free memory floor, attention temperature, and CARVE attention-layer placement to keep long-context performance.
- **In plain words**: Language models normally need some way of knowing word order, and a common method (RoPE) works well only up to the length seen during training. This paper looks at turning an existing transformer into a faster hybrid model by dropping that position method, and reports that timing matters: removing it late in the conversion costs about 7.3 points that are never recovered, while removing it early costs little. The authors also report that when the model runs past its training length, the failure sits in the faster layers, which hold on to more history than they saw in training, and that two simple fixes address this.
- **Why it matters**: The text claims the hybrids match or beat their RoPE versions at 256k tokens (four times the trained length) and decode 3x faster with 3% of the KV cache, which would matter for cheaper long-context models if it holds up. The text says code and models will be released soon, so these claims are not yet independently checkable from the abstract alone.
- **Background needed**: - Transformer: a neural network whose attention layers let each token look at others in the sequence.
- Positional encoding: a way of telling the model word order; RoPE is one common scheme.
- Linear attention / state-space layers: cheaper recurrent layers that compress history into a fixed-size state instead of storing every token.
- Hybrid model: a mix of recurrent layers with a few full attention layers.
- Upcycling / distillation: building a new model from a pretrained one rather than training from scratch.
- KV cache: the memory a model stores for past tokens during generation; smaller means cheaper long text.
- Trained length: the longest sequence length the model saw during training; performance often degrades beyond it. · level: research-level
- Matched keywords: transformer, attention, pretraining, distillation

<details><summary>Original abstract</summary>

Hybrid language models interleave linear-attention or state-space layers with a few softmax-attention layers. Because the recurrent layers encode token order, hybrids pretrained from scratch can drop positional encodings, but the cheap route to a hybrid, upcycling a pretrained transformer, inherits the teacher's rotary embeddings (RoPE) and their limit at the trained length. Gordian removes RoPE during upcycling, with no pretraining, once two things are right. Timing: removed late in distillation, RoPE costs 7.3 points that the model never recovers; removed on random steps early, it costs little. Memory: past the trained window the hybrid fails not in attention but in the linear layers that now carry position, which keep more history than they saw in training; a training-free memory floor and attention temperature correct this, and CARVE places the attention layers. On eight hybrids from four base models, our NoLo models stay within 3 points of their RoPE twins inside the trained window in 22 of 24 cells and match or beat them at 256k, four times the trained length, while decoding 3x faster than the dense base with 3% of its KV cache. On natively pretrained Qwen3.5, NoPE leads its RoPE twin at 2B and is level at 4B except at 128k; pretrained from scratch, it also beats RoPE. (Code and models will be released soon.)

</details>

## Machine learning theory

### [Heterodyne Is All You Need: Optimal and Robust Single-Copy Non-Adaptive Gaussian State Learning](https://arxiv.org/abs/2612.18669)
*Bo-Syun Pan, Zhihan Zhang, Senrui Chen et al.* · `quant-ph` · arXiv:2612.18669v1 · relevance 0.23

- **In one sentence**: For n≥2 bosonic modes, heterodyne detection is shown to be sample-optimal among single-copy, non-adaptive Gaussian measurements for pure-state tomography, mixed-state tomography, and nearest-pure-state learning, with the mixed-state copy complexity scaling as Θ(n³E²/ε²) versus Θ̃(E/ε²) for one mode.
- **In plain words**: This paper studies how many measurements are needed to figure out an unknown Gaussian quantum state, the kind of state used to describe light in many optical systems, when the system has several modes (independent light channels). The authors show that one specific measurement method, called heterodyne detection, is as efficient as any measurement of its type can be for several related estimation tasks. They also find that for mixed (noisy) states, the number of copies needed grows in a different way once there is more than one mode, rather than following the simpler pattern seen with a single mode.
- **Why it matters**: Gaussian states are central to quantum technologies such as optical quantum computing and communication, so knowing the cost of characterizing them matters for practical experiments. The paper's lower bounds give a benchmark for judging whether more complex, adaptive measurement schemes actually gain anything; the abstract itself does not go further than this.
- **Background needed**: - Quantum state: a mathematical description of a quantum system's possible measurement outcomes, here of light modes.
- Gaussian state: a bosonic state whose statistics are fully described by a mean and a covariance matrix (a table of correlations); common in optics.
- Mode: an independent channel or degree of freedom in which light (a bosonic system) can carry quantum information.
- Tomography: reconstructing an unknown state from repeated measurements.
- Sample (copy) complexity: how many copies of the unknown state must be measured to reach a target accuracy.
- Single-copy, non-adaptive measurement: each copy is measured once with a fixed scheme, with no feedback from earlier results.
- Heterodyne detection: a standard optical measurement that mixes the signal with a reference beam and measures both quadratures (position-like and momentum-like components) at once.
- Trace distance: a standard measure of how distinguishable two quantum states are. · level: research-level
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

Gaussian states are ubiquitous models of bosonic systems and central resources for quantum technologies, making their efficient characterization an important task. Non-adaptive Gaussian measurements simplify implementation by avoiding feedback, but their optimal sample complexity remains unresolved for multimode systems. Here we show that, for $n\geq 2$ modes, heterodyne detection achieves optimal sample complexity for three Gaussian state learning tasks among all single-copy, non-adaptive Gaussian measurements: pure-state tomography, mixed-state tomography, and learning the nearest pure state of a mixed Gaussian input. Surprisingly, for learning $n$-mode mixed Gaussian states with covariance $\|\Sigma\|_{\mathrm{op}} \leq E$ to $\varepsilon$ trace-distance accuracy, the optimal number of copies transitions from $\widetilde{\Theta}(E/\varepsilon^{2})$ for $n=1$ to $\Theta(n^{3}E^{2}/\varepsilon^{2})$ for $n\geq2$; thus the energy dependence is linear only in the single-mode case. Our protocols expand the toolkit of experimentally accessible methods for bosonic-state learning, while our lower bounds provide a benchmark for assessing the benefits of more demanding measurement schemes.

</details>

### [Resolvent-Preconditioned Conformal Prediction for DeepONet Surrogates of Stochastic Partial Differential Equations under Distribution Shift](https://arxiv.org/abs/2612.18771)
*Huy Hoang Le, Kim-Anh Nguyen, Guang Lin* · `cs.LG` · arXiv:2612.18771v1 · relevance 0.21

- **In one sentence**: A physics-residual conformal prediction framework, with a Poisson-resolvent preconditioner, a moment-decoupled DeepONet, and last-layer Laplace variance, aimed at giving calibrated uncertainty bands for DeepONet surrogates of stochastic PDEs under distribution shift.
- **In plain words**: The paper looks at fast learned stand-ins (surrogates) for equations that describe physical systems with randomness, such as groundwater or heat flow. These stand-ins can be wrong when the conditions they face differ from their training data, and standard methods for attaching error bars then stop covering the true values. The authors propose a way to measure the error using the underlying physics, and report that their configurations keep coverage near the target level on several benchmarks where standard baselines fail.
- **Why it matters**: Reliable error bars for learned physics surrogates matter when they are used outside their training range, which is common in engineering and geoscience. The text reports coverage gains and some theoretical guarantees, but it is a single preprint, and its benchmarks and stated limits (sensor aliasing, forcing misspecification, aggressive posterior contraction) suggest the scope is narrower than the title implies.
- **Background needed**: - Conformal prediction: a method that wraps any model to produce prediction intervals with a guaranteed long-run coverage rate, given exchangeable calibration data.
- Distribution shift: when deployment data differ from training data, which can break coverage guarantees.
- Stochastic PDE: a partial differential equation with random inputs (e.g., random material properties or forcing).
- DeepONet: a neural network that learns a mapping from input functions to output solution functions.
- Surrogate model: a fast approximate model standing in for an expensive simulator.
- Residual: how far a predicted solution is from satisfying the governing equation.
- Poisson resolvent and discrete sine transform: tools from linear algebra that invert a simple diffusion operator, used here to convert residuals into solution-error estimates.
- Energy norm: a measure of error size tied to the physics of diffusion.
- Laplace approximation: a way to estimate model uncertainty around a trained network's weights.
- Winkler score: a combined measure of interval width and miss penalty, lower is better. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

We propose a physics-residual conformal prediction framework for Deep Operator Network (DeepONet) surrogates of stochastic partial differential equations under distribution shift. Data-driven conformal wrappers lose coverage when shifted errors exceed training-range cutoffs, whereas raw residuals amplify high-frequency oscillations and mix forcing with bias. Assuming known forcing metadata, we precondition equation residuals with a constant-coefficient Poisson resolvent via the discrete sine transform, integrating twice spatially to track solution error in energy space without out-of-distribution solution labels at deployment. Pairing this resolvent with a moment-decoupled DeepONet and last-layer Laplace variance separates aleatoric scatter from epistemic error without ensembles, while optional weak-form Galerkin updates refine sparse-sensor predictions. We prove two-sided energy equivalence for elliptic diffusion, bound reconstruction and nonlinear perturbations, and establish finite-width bands, finite-sample marginal validity for unweighted exchangeable calibration, and drift-dependent bounds for similarity-weighted calibration under explicit assumptions. Across elliptic, cubic, two-dimensional, geological (20-seed confidence intervals), and 5-seed parabolic benchmarks, the proposed DeepONet configurations maintain near-nominal to conservative field-level coverage where standard conformal baselines collapse. On one-dimensional linear diffusion, they achieve up to 3.5-fold lower Winkler scores than coverage-compliant baselines. Five-seed ablations also identify limits under extreme sensor aliasing, forcing misspecification, and aggressive posterior contraction.

</details>

## Large language models

### [FitKV: Fitting the KV Cache Budget to Each Inputfor Long Context Inference](https://arxiv.org/abs/2612.17470)
*Paul Trust* · `cs.CL` · arXiv:2612.17470v1 · relevance 0.20

- **In one sentence**: FitKV is a training-free method that sets a per-input KV cache budget for long-context LLM inference, based on how much the final prompt queries agree on where to attend, and is evaluated on ten long-context datasets against fixed-budget eviction baselines.
- **In plain words**: Large language models store a memory of every word they have read while answering, and for long documents this memory takes up a lot of space. Existing tools trim it by keeping the same amount for every input, even though some inputs need much more than others. This paper proposes a way to choose the amount separately for each input, without retraining the model.
- **Why it matters**: Long-context use is common, so memory savings that keep accuracy matter in practice. The paper's own analysis suggests the reported gain comes mostly from keeping a larger cache rather than from smarter allocation, and it notes the agreement signal does not track how much cache an input needs, so the benefit should be read with that caveat.
- **Background needed**: - KV cache: the stored keys and values for previously read tokens, reused to generate each new word; it grows with prompt length and dominates memory in long inputs.
- Eviction methods: approaches that delete some cached tokens to save memory, usually keeping a fixed number.
- Token budget: the number of tokens kept in the cache.
- Attention: the mechanism by which a model weighs which earlier tokens matter for the current output.
- Training-free: the method works on an existing model without additional training.
- Benchmarks named: NarrativeQA, HotpotQA, TREC, PassageRetrieval are standard long-context test datasets; Qwen2.5 is a family of open language models. · level: research-level

<details><summary>Original abstract</summary>

The key value (KV) cache of a large language model (LLM) dominates memory in long context inference. Eviction methods shrink it by keeping the same number of tokens for every input, although how much an input needs varies widely. We ask whether this budget can be set per input without training, and propose FitKV, which reads how strongly the final prompt queries agree on where to attend and sets a budget between a user given minimum and the full prompt. On ten long context datasets, from NarrativeQA and HotpotQA to TREC and PassageRetrieval, FitKV improves on the best fixed budget baseline in ten of twelve settings, and with a minimum of 128 tokens it stays within 0.6 points of the full cache on question answering with Qwen2.5 models, where the best baseline loses 4 to 7 points. The budgets that FitKV assigned show why: it keeps 65 to 87% of the prompt, and a fixed budget of 2,048 tokens comes within 0.5 points of its accuracy, so the gain reflects a larger cache and not a better allocation. The agreement signal varies little between inputs and does not track the cache that an input needs. Code is available at https://github.com/paultrust26/FitKV.

</details>

### [CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications](https://arxiv.org/abs/2612.18082)
*CAMEL-AI. org, Guohao Li, Wendong Fan et al.* · `cs.CL` · arXiv:2612.18082v1 · relevance 0.13

- **In one sentence**: Introduces CAMEL, an open-source multi-agent framework (built on evolvability, scalability, statefulness, and code-as-prompt) meant as research infrastructure for studying how agent systems scale, and reports evaluations on 30+ benchmarks and applications.
- **In plain words**: This paper describes CAMEL, a software toolkit for building teams of AI programs that work together on tasks, such as several language-model "agents" cooperating. The authors aim to give researchers a shared base for studying whether adding more agents, environments, and rounds of evolution produces predictable gains. They say they tested the framework on more than 30 benchmarks and applications across several domains, and that it is open source with over 18,000 GitHub stars.</plain>
<parameter name="why">Multi-agent systems are a growing area of AI work, and a shared, open infrastructure could make comparisons between studies easier. The text does not show how well the scaling-law hypothesis holds up; it is a stated goal, so the framework's value for that question is still to be seen.</why>
<parameter name="background">- Large language model (LLM): an AI system trained on large amounts of text that can generate and interpret language.
- Agent: an LLM-driven program that takes actions, such as calling tools or writing code, to pursue a goal.
- Multi-agent system: several such agents interacting, often by passing messages.
- Scaling law: an empirical pattern where performance changes predictably as a quantity (here, number of agents) grows.
- Benchmark: a standard test set used to compare systems.
- Open-source, Apache-2.0 license: the code is publicly available and free to use and modify under specified terms.
- GitHub stars/forks: popularity and reuse indicators for a code project, not measures of research quality.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

While research on multi-agent systems has shown their potential to handle increasingly complex tasks, we aim to provide a research infrastructure for finding the scaling laws of agents, which we hypothesize emerge from scaling the number of agents, environments, and evolution. Guided by this, we propose CAMEL, a multi-agent framework built on four core principles: evolvability, scalability, statefulness, and code-as-prompt. It provides a suite of plug-and-play modular components, with interfaces designed for both autonomous coding agents and human developers. We empirically evaluate the framework on 30+ benchmarks and applications across several domains, demonstrating its generality and effectiveness. CAMEL is open-sourced under the Apache-2.0 license and has received over 18,000 stars and 2,200 forks.

</details>

## Computer vision

### [LesionCompass: Probing Location Understanding in Text-Prompted 3D Medical Models](https://arxiv.org/abs/2612.18862)
*Th\'eo Danielou, Antoine Saporta, Pierre Manceron et al.* · `cs.CV` · arXiv:2612.18862v1 · relevance 0.12

- **In one sentence**: LesionCompass builds location-sensitive text prompts from lesion segmentation datasets to test whether text-prompted 3D medical segmentation and vision-language models actually use the stated anatomical location, releasing the LesionLoc-BodyCT benchmark for CT scans.
- **In plain words**: Some AI tools can be asked in plain language to outline a tumour or lesion in a 3D medical scan. This paper asks whether those tools really pay attention to where the lesion is, or just respond to its name. The authors built prompts that differ only in the stated location and a benchmark of 4,257 CT scans with 14,737 lesions across five thoracic and abdominal organs.
- **Why it matters**: Radiologists would need a tool to respect location words for it to be useful, so this matters for trust in natural-language medical imaging tools. The text reports that most dedicated models tested failed to use the location zero-shot, while a frontier LLM agent could, and that training on the benchmark partly closed the gap; how this carries over to clinical use is not shown.
- **Background needed**: - Segmentation: automatically outlining a region (here, a lesion) in an image, producing a mask.
- 3D CT scan: a stack of X-ray cross-sections forming a volume of the body.
- Lesion: an abnormal patch of tissue, such as a tumour.
- Text-prompted model: a system that takes a written instruction describing what to segment.
- Vision-language model (VLM): an AI that jointly processes images and text.
- Zero-shot: tested without any extra training on the new benchmark.
- LLM agent: a large language model that can run steps or tools to answer a request.
- Benchmark: a standard dataset and test used to compare systems. · level: research-level

<details><summary>Original abstract</summary>

In medical imaging, text-prompted 3D segmentation models and 3D vision--language models (VLMs) promise natural-language interaction for radiologists, yet their benchmarks name organs or lesion classes or use whole reports, so whether they use anything beyond a class name remains untested. We test this with prompts that differ only in the location they state, following radiological conventions. LesionCompass converts lesion segmentation datasets into prompts and questions built so that each designates exactly its target lesions, and a model ignoring the location is penalized. Applied to AbdomenAtlas 3.0 and LIDC-IDRI, it yields LesionLoc-BodyCT: 4,257 CT scans, 14,737 lesions across five thoracic and abdominal organs, 60,877 text--mask pairs and 37,167 questions. Zero-shot, most dedicated models we tested fail to use the stated location, whereas a frontier LLM agent can, and training on LesionLoc-BodyCT partly closes this gap. LesionCompass' code and LesionLoc-BodyCT's data are publicly available at https://github.com/raidium-med/LesionCompass.

</details>

### [Cross-modal Heterogeneous Privileged Policy Optimization for Medical Image Understanding](https://arxiv.org/abs/2612.18150)
*Juntao Jiang, Wenqi Zhong, Guangyu Guo et al.* · `cs.CV` · arXiv:2612.18150v1 · relevance 0.12

- **In one sentence**: HiPPO is an on-policy distillation framework that transfers knowledge from several frozen, heterogeneous medical foundation models (visual, dense-supervised, and vision-language) into a compact vision-only student, evaluated on a new volumetric benchmark (MedBridge-Bench).
- **In plain words**: Large AI models trained on medical scans know a lot, but hospitals often prefer small image-only models that are cheap and simple to run. This paper proposes a way to pass knowledge from several different large "teacher" models into one small student model, even though the teachers work in different formats. The authors report that the small model improves and performs competitively, and that the teachers and extra training-only inputs are removed at use time.
- **Why it matters**: Deploying compact models in clinics is a practical constraint, so a method that compresses several different expert models into one could be useful. The text does not show how it compares with other distillation methods beyond the stated "competitive" performance, so its significance is unclear from this summary alone.
- **Background needed**: - Foundation model: a large model pretrained on broad data, later reused for specific tasks.
- Knowledge distillation: training a small "student" model to imitate one or more larger "teacher" models.
- On-policy distillation: the student generates its own outputs during training, and the teachers give feedback on those outputs.
- Vision-language model: a model that links images with text descriptions.
- Privileged information: extra inputs (here, annotation-derived views) available only during training, not at deployment.
- Codebook: a fixed set of learned representation vectors from which candidates are selected.
- Volumetric imaging: 3D scans such as CT, MRI, and PET/CT.
- Voxel: a single 3D pixel in a scan. · level: research-level

<details><summary>Original abstract</summary>

Foundation models for medical imaging now span self-supervised vision, dense supervision, and vision--language learning, offering complementary knowledge about structure, localization, and semantics. Clinical deployment, however, still favors compact vision-only models, and transferring from such heterogeneous teachers jointly is difficult because their modalities, objectives, and representation spaces do not match. We introduce HiPPO, an on-policy distillation framework that transfers heterogeneous multimodal foundation models into a compact vision-only student. Conditioned on the current student state, HiPPO samples candidate representations as binary selections over a unified codebook, scores each in the native space of every applicable teacher via teacher-specific projectors and compatibility functions, and reinforces candidates with stronger group-relative feedback. The selected representations drive position-wise visual distillation from frozen visual foundation models and privileged semantic distillation from a frozen medical vision--language model conditioned on annotation-derived views available only during training. We further establish MedBridge-Bench, spanning case-level disease diagnosis and voxel-level lesion recognition over more than 18{,}000 volumetric CT, MRI, and PET/CT studies. Across these settings, HiPPO improves compact medical vision models and attains competitive performance, while all teachers,privileged inputs, and policy modules are discarded at inference.

</details>

## Reinforcement learning

### [Poisoning Preference Learning through Indirect Behavioral Comparisons](https://arxiv.org/abs/2612.17720)
*Robin Sieber, Lukas Fluri, Xin Chen et al.* · `cs.LG` · arXiv:2612.17720v1 · relevance 0.40

- **In one sentence**: The paper shows that reward models in RLHF rank behaviors by average wins against all alternatives (Borda-style), so adding comparisons with irrelevant options can flip a pairwise preference, and derives a label-flip poisoning attack on HH-RLHF data that raises unsafe responses in a Qwen3-1.7B policy.
- **In plain words**: Companies often train chatbots using crowdsourced "which answer is better?" comparisons. This paper argues that a bad actor can change how a chatbot behaves without ever writing a clearly unsafe preference, because the training method judges each behavior by how it fares against everything else, not just against its direct rival. In experiments, flipping 5% of the labels in a standard safety dataset (none of them refusal-versus-unsafe pairs) raised unsafe answers from 16% to 28% for one training method and from 16% to 23% for the other.
- **Why it matters**: It points to a gap in auditing preference datasets: checking only head-to-head comparisons may miss manipulation. It is relevant to the safety of post-training pipelines, though the evidence here comes from one small model and one dataset, so generality is not established by this text alone.
- **Background needed**: - RLHF (reinforcement learning from human feedback): training a model to match human preference labels, usually via a learned reward model.
- Nash learning from human feedback (NLHF): an alternative that picks the behavior that beats every other in direct comparisons.
- Borda count: a voting rule that scores each option by its average wins against all others.
- Social choice theory: the study of how group preferences are aggregated, including voting paradoxes.
- Label flip: changing the recorded winner in a fraction of the training comparisons.
- Preference data: crowdsourced pairs of answers marked as preferred or not, used to train models. · level: research-level
- Matched keywords: reinforcement learning, reward model, RLHF

<details><summary>Original abstract</summary>

Preference data for post-training language models increasingly come from crowdsourced datasets. A malicious actor who wants future models to refuse less could contribute comparisons in which users prefer unsafe answers over refusals, but such an attack is easy to detect and filter. We show that the attacker does not necessarily need to poison these comparisons. Building on recent work that connects post-training with social choice theory, we view preference data as a behavioral tournament, in which behaviors recur across prompts and compete against all other behaviors. In this view, the reward model of reinforcement learning from human feedback (RLHF) ranks behaviors like the Borda count, by their average wins against all others, so adding comparisons against irrelevant alternatives can flip the preference between two behaviors. Nash learning from human feedback (NLHF) instead selects the behavior that wins every direct comparison. In controlled experiments on safety, sycophancy, and response language, reward models reverse the direct preference in all nine settings as predicted by the tournament, while pairwise preference models keep it in eight. We then derive a poisoning attack from this view and study it in its simplest form, label flips in a fixed dataset. Flipping 5% of the labels of HH-RLHF, none of them between a refusal and an unsafe answer, raises the share of unsafe responses of a Qwen3-1.7B policy to harmful requests from 16% to 28% after RLHF and from 16% to 23% after NLHF, and lowers refusals after RLHF from 61% to 42%. Auditing preference data therefore requires checking how each target behavior fares against all others, not only against each other.

</details>

### [Budget-Distribution Reinforcement Learning (BDRL)](https://arxiv.org/abs/2612.18022)
*Xiaomin Li, Aakash Goel, Shengjie Ma et al.* · `cs.LG` · arXiv:2612.18022v1 · relevance 0.24

- **In one sentence**: BDRL trains language models to maximize expected success under a chosen distribution of test-time sampling budgets (how many attempts are drawn per prompt), generalizing pass@1, pass@k, and MaxRL objectives, and is evaluated against GRPO and MaxRL on math and code benchmarks.
- **In plain words**: Many AI systems try a problem several times and keep the best answer, but standard training usually only tries to make the first attempt succeed. This paper proposes training a model for the success rate you would get if the number of tries were drawn from a chosen distribution, so the training matches how the system is actually used. On math and code tests, the authors report that this helped the model solve more problems when given many attempts, while keeping first-try accuracy comparable in several cases.
- **Why it matters**: Deployed systems often sample several answers per request, so training that accounts for this may matter for practical use. The paper's finding that the training budget mix works as a tunable trade-off between first-try and many-try success is a useful practical point, though the results come from a limited set of models and benchmarks described in the text.
- **Background needed**: - Reinforcement learning (RL) post-training: adjusting a language model using reward signals, here whether an answer is verifiably correct.
- pass@1: the chance a single attempt succeeds. pass@k: the chance at least one of k attempts succeeds.
- GRPO and MaxRL: existing RL training methods used as baselines.
- Policy gradient: the update rule that nudges the model toward higher-reward behavior; here each prompt is weighted by its success probability.
- Test-time sampling budget: how many answers the system generates for one prompt when deployed.
- Hard prompts: problems the model solves rarely, which get more weight under larger budgets. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Reinforcement learning from verifiable rewards (RLVR) typically optimizes single-attempt success (pass@1) or likelihood-inspired objectives, yet deployed systems often draw several samples per prompt, and the number varies across requests. We introduce Budget-Distribution Reinforcement Learning (BDRL), which trains for expected success under a specified distribution over test-time sampling budgets. The resulting policy gradient reweights each prompt by its success probability: larger budgets shift learning signal toward hard prompts. BDRL recovers expected-reward RL, fixed-budget pass@k optimization, and the truncated maximum-likelihood objective of MaxRL as special cases, and admits an approximate plug-in implementation for existing RLVR pipelines. We compare BDRL with GRPO and MaxRL on mathematical reasoning (SmolLM2-360M, Qwen3-1.7B, Qwen3-4B; nine model-benchmark pairs) and code generation (Qwen3.5-9B on LiveCodeBench). GRPO improves pass@1 in all nine mathematics pairs but solves fewer problems than the starting model at the largest evaluated budget. In seven pairs, at least one fixed-budget BDRL policy improves pass@1 without this loss of coverage. On Qwen3-4B BeyondAIME, for example, GRPO raises pass@1 from 4.0% to 9.4% but lowers pass@4096 from 65.0% to 55.0%, whereas BDRL-K8 reaches a similar pass@1 (9.6%) while raising pass@4096 to 83.0%. In code generation, the budget distribution acts as a dial: a small-budget mixture (1/2/5) attains the highest pass@1 (46.0%), while a larger-budget mixture (8/16/32) trades 4.8 points of pass@1 for 5.3 points of pass@128. Training on the evaluation budget distribution does not consistently maximize expected success under it, so the training budget distribution is best treated as a tunable design choice in RL post-training.

</details>

## AI safety and alignment

### [CALM: Construct Alignment in Language Models](https://arxiv.org/abs/2612.17769)
*Jiaee Cheong, Onur Altay Topalo\u{g}lu, Yusuf Meri\c{c} Karada\u{g} et al.* · `cs.AI` · arXiv:2612.17769v1 · relevance 0.15

- **In one sentence**: CALM proposes a framework that tests whether LLM and VLM evaluation measures actually track the constructs they claim to measure (fairness, privacy, robustness, safety, truthfulness), using minimal semantic interventions on target content.
- **In plain words**: Benchmarks are often assumed to measure what they say, such as whether a chatbot is fair or truthful. This paper checks whether that assumption holds by making small, targeted changes to a prompt that alter only the trait being measured, then seeing whether the model's behavior and the score move in step. The authors report that this method detects misalignment, that alignment varies by construct, model, and context, and that model rankings often change when the trait is measured differently.
- **Why it matters**: If benchmark scores do not track the intended trait, conclusions about which model is safer or more capable may be unreliable, which matters for how models are compared and deployed. The text does not establish how widely these findings generalize beyond the settings tested.
- **Background needed**: - Construct: the abstract trait a test is meant to capture (e.g., truthfulness), as opposed to the specific test items.
- Operationalization: the concrete way a trait is turned into a measurable score.
- Black-box vs open-source models: black-box models are accessed only through an interface; open-source models expose their internals.
- Foundation models: large general-purpose AI models, including language and vision-language models.
- Construct validity: the degree to which a measurement truly reflects the trait it names.
- Model rankings: the ordering of models by score; if it changes across settings, the comparison is fragile. · level: intermediate
- Matched keywords: alignment

<details><summary>Original abstract</summary>

Evaluation of large language models (LLMs) and vision-language models (VLMs) relies on the assumption that evaluation measures the constructs they claim to assess. Yet, whether these measurements are construct-aligned remains largely un- explored, which may lead to incorrect assumption about model capability. We formalize construct alignment as the consistency between a target construct, model behavior, and its evaluation measurement, and introduce CALM, a framework for evaluating construct alignment across black-box and open-source foundation models. CALM uses atomic semantic interventions that modify a target construct while minimizing changes to non-target content, and evaluates whether model behavior and measurements respond consistently to these interventions. We conduct experiments across multiple constructs (fairness, privacy, robustness, safety and truthfulness), datasets, tasks, models, settings, and metrics. Our results reveal that CALM is effective at detecting construct misalignment and there exists variation in alignment across constructs and models, with alignment often dependent on context and operationalization. We further find that model rankings are largely unpreserved across most settings, suggesting that conclusions about model capability can depend substantially on how constructs are operationalized.

</details>

### [Back to Reverse-Time Dynamics: Quantifying Intrinsic Text-Conditioned Jailbreak Sensitivity in Text-to-Image Generative Models](https://arxiv.org/abs/2612.18001)
*Yuhan Lyu, Lu Yu, Shuofeng Liu et al.* · `cs.LG` · arXiv:2612.18001v1 · relevance 0.15

- **In one sentence**: The paper proposes a theoretical sensitivity measure, Local Jailbreak Sensitivity, that links how text-conditioning perturbations propagate through the reverse-time generative dynamics of text-to-image models to their jailbreak risk, and tests the link empirically.
- **In plain words**: Text-to-image AI models can still be tricked into producing harmful images even with safety filters in place. This paper asks whether the cause lies partly in how these models generate images step by step, rather than only in the clever prompts attackers write or the safeguards builders add. The authors define a sensitivity score for how much small changes in the text instructions shift the risk of a harmful output, and they report experiments in which this score tracks with attack success rates.
- **Why it matters**: Most work on this problem focuses on attacks and defenses, so a view based on the generation process itself is a different angle worth knowing about. The text says the findings are complementary to existing attack- and defense-focused studies, and it does not claim a practical fix; how far the theory generalizes to real systems is something the reader should judge from the full paper.
- **Background needed**: - Text-to-image (T2I) models: AI systems that generate pictures from written descriptions.
- Jailbreak attack: a crafted prompt meant to get a model to bypass its safety rules and produce disallowed content.
- Reverse-time generative dynamics: image generation often starts from random noise and gradually refines it into an image; "reverse time" refers to this denoising process run step by step.
- Continuous-time framework: describing that gradual process with smooth mathematical equations rather than discrete steps.
- First-order sensitivity: how much an output changes in response to a very small change in input, measured by its linear rate of change.
- Surrogate: a smooth, differentiable stand-in for a quantity that is hard to measure directly, here expected jailbreak risk.
- Two-sided bounds: upper and lower limits on a quantity, showing when it stays within a range.
- Attack success rate: the fraction of attack attempts that produce the disallowed output. · level: research-level
- Matched keywords: jailbreak

<details><summary>Original abstract</summary>

Text-to-image (T2I) models remain vulnerable to jailbreak attacks despite increasingly sophisticated safeguards. This persistence suggests that jailbreak sensitivity is likely to be inherently tied to the generative process shared across T2I models. Existing studies mainly focus on designing adversarial prompts and safeguard mechanisms, but the role of the generative process in this persistent vulnerability remains underexplored. In this work, we investigate, from an analytical perspective, how text-conditioning perturbations propagate through reverse-time generative dynamics and influence jailbreak-risk sensitivity. We formulate T2I models within a unified continuous-time framework and introduce Local Jailbreak Sensitivity (LJS), which quantifies the first-order sensitivity of a differentiable surrogate for expected jailbreak risk to text-conditioning perturbations. We establish two-sided bounds on LJS, identifying sufficient conditions for non-vanishing sensitivity and characterizing how safeguard regularity and an intrinsic drift amplification factor constrain jailbreak sensitivity through reverse-time latent transport. These bounds provide a dynamics-based characterization of jailbreak-risk sensitivity independently of specific attack strategies. We further examine whether this theoretical link manifests in practical T2I models. Our experiments reveal non-negligible risk-relevant generative responses along adversarial conditioning directions, a positive association between directional generative responses and LJS, and a positive association between average LJS and empirical attack success rates. Together, these findings highlight the role of generative dynamics in shaping jailbreak-risk sensitivity and provide a complementary perspective to existing attack- and defense-oriented studies.

</details>

## Interpretability

### [MechAudit: Mechanistic Auditing of Gender Bias in AI-assisted Asylum Adjudication using Sparse Autoencoders](https://arxiv.org/abs/2612.18756)
*Strahinja Klem, Stergios Aidinlis, Noura Al Moubayed* · `cs.AI` · arXiv:2612.18756v1 · relevance 0.28

- **In one sentence**: The paper applies Batch Top-K sparse autoencoders to a BERT model trained on Asylex refugee-status decisions, uses a feature-based steering vector to flip gender signals on borderline cases, and proposes a "Gender-Neutrality Window" metric to flag predictions for human review.
- **In plain words**: Automated tools are being considered for sorting asylum cases, and they may pick up unfair gender patterns from past decisions in ways that are hard to see. The authors open up a language model trained on refugee-status texts, find internal features that carry gender information, and nudge them to see whether the predicted outcome changes. They report that this works on borderline cases while keeping accuracy higher than simpler counterfactual baselines.
- **Why it matters**: Asylum decisions carry serious consequences, and the text argues that existing ways of hiding protected traits often fail to remove gender effects. The proposed flagging metric and its link to EU AI Act compliance are of interest to regulators and auditors, but the text alone does not show how well the metric works in practice or whether it would hold up in real procedures.
- **Background needed**: - Mechanistic interpretability: studying the internal parts of a neural network to understand what they represent and how they drive outputs.
- Sparse autoencoder: a tool that splits a model's internal activity into a larger set of more readable, mostly-off features.
- Steering vector: a direction added to the model's internal state to push its behaviour one way, here to change the gender signal.
- BERT: an established language model that reads text and produces predictions; used here as the classifier.
- Counterfactual baseline: a comparison method that changes inputs in other ways to test the effect of a trait.
- Borderline cases: decisions near the decision threshold, where small changes can flip the outcome.
- EU AI Act: European Union regulation governing high-risk AI, including administrative uses. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

The integration of automated processing systems into asylum adjudication introduces severe risks of embedding historical prejudices within algorithmic "black boxes". Whilst existing mitigation strategies attempt to mask protected characteristics, they frequently fail to disentangle highly non-linear biases from predictive outcomes, leaving vulnerable applicants at risk of procedural harm. To overcome the auditing limitations of current methods, we introduce Mechanistic Interpretability to AI-assisted administrative adjudication. By applying Batch Top-K Sparse Autoencoders to a BERT model applied on the Asylex corpus of refugee status determinations, we extract highly interpretable representations of the model's internal reasoning. This deep decomposition allows us to construct a targeted vector, known as a steering vector, capable of isolating and inverting gender signals on-the-fly, known as steering. On borderline cases where gender disproportionately influences outcomes, our feature-steering intervention successfully alters gender predictions whilst preserving significantly higher task accuracy than counterfactual baselines. Building on these interventions, we define the Gender-Neutrality Window, the probability range between original and steered predictions. It functions as an automated, auditable metric that clearly flags boundary-crossing predictions requiring mandatory human review. Ultimately, this framework bridges the gap between theoretical AI regulation and practical application, offering a concrete mechanism for statutory compliance and continuous bias monitoring under frameworks such as the EU AI Act.

</details>

### [A Two-Axis Evaluation Metric for Trustworthiness in Sparse Autoencoders for Mechanistic Interpretability](https://arxiv.org/abs/2612.18644)
*Bill Kay, Bhaskarjit Sarmah, Stefano Pasquali* · `cs.AI` · arXiv:2612.18644v1 · relevance 0.27

- **In one sentence**: Proposes two source-free checks for whether the explanations (reason-codes) that sparse autoencoders attach to automated decisions can be trusted: an input-scope check from label-free reconstruction error, and a "recovery-gap" check measuring whether the surfaced top-k latents still carry the concept that drove the decision.
- **In plain words**: Some AI systems give a reason for each automated decision, and a tool called a sparse autoencoder is one way to pull those reasons out of a model's internal activity. This paper asks how a bank-style model-risk reviewer could check whether those reasons are trustworthy without access to the vendor's code or data. The authors propose two checks and report that, on a deployed financial tool-selection agent and a public autoencoder suite, the checks catch different problems, with one concept out of five flagged by a pre-set criterion.
- **Why it matters**: Regulators in model-risk settings ask for interpretability evidence, but deployers often cannot see how a vendor built the model, so checks that need no hidden reference labels could matter for auditing. The text supports the claim that the two checks are non-redundant on the cases shown, but it rests on a single-concept example and a small set of audited systems, so how far it generalizes is unclear.
- **Background needed**: - Sparse autoencoder (SAE): a model trained to represent a network's internal activity as a small set of "latents," each ideally tied to one concept.
- Reason-code: the short justification a system attaches to a decision.
- Reconstruction error: how well the SAE can rebuild the original activity; low error suggests the input is familiar to it.
- Top-k surfaced explanation: the handful of latents shown to a human as the reason.
- Decodability / recovery-gap: how well a concept can still be read from the shown latents versus the full code; a gap means the explanation lost the concept.
- Permutation test and confidence interval: standard statistical tools for checking whether an effect is larger than chance and how precise it is.
- Model-risk guidance: US banking regulatory expectations for validating models. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

Sparse autoencoders (SAEs) supply \emph{reason-codes}: the justifications an agentic system attaches to an automated decision, which in regulated settings a model-risk analyst must validate. Current U.S.\ model-risk guidance asks for \emph{interpretability measures} in validation and concedes that a deployer may never receive the vendor's code, data, or methodology. We make two axes of reason-code trustworthiness operational and \emph{source-free}, needing no ground-truth feature dictionary. Axis~1 asks whether an input is \emph{in scope} for the SAE, read from label-free per-input reconstruction metrics. Axis~2 asks whether the surfaced explanation carries the concept that drove the decision: we introduce the \emph{recovery-gap}, the drop in decodability from the full latent code to the surfaced top-$k$, measured on matched pairs differing only in the concept. Auditing a deployed financial tool-selection agent and a public SAE suite, we show the checks are non-redundant: reconstruction is computed on the full code and never inspects the surfaced subset, so encoding fidelity does not constrain selection fidelity. That the blindness bites is an existence result, shown on a single concept: its reconstruction is indistinguishable from the in-distribution reference ($\Delta$ rel\_err $0.0009$, $95\%$ CI $[-0.004,+0.006]$, against a scale reaching $4.12$ off-manifold), yet its four-latent surfaced set decodes it no better than four random latents would. Of five concepts admitted by a pre-registered floor criterion, the check fires on one. Every effect we report carries a confidence interval and, where applicable, a permutation test, and every number regenerates from a tagged baseline. Our axes abut two of the three axes of prior work, which requires supervised feature dictionaries; the third is a distinct requirement we scope rather than claim.

</details>

## AI for mathematics

### [Proof-carrying hypothesis testing: certified statistical inference by AI](https://arxiv.org/abs/2612.17446)
*Patrick Rubin-Delanchy, Andrew Jones* · `cs.AI` · arXiv:2612.17446v1 · relevance 0.23

- **In one sentence**: The paper proposes "proof-carrying hypothesis testing," in which an AI produces a statistical test for a linear model together with a machine-checked formal proof of its finite-sample validity, and demonstrates it on thirteen datasets.
- **In plain words**: The paper asks whether a computer can not only run a statistical test on someone's data but also hand back a formal, machine-checked proof that the test's conclusion is trustworthy, without the data being shown to the AI. The authors set up such a protocol for a common kind of model (linear regression), where the scientist fixes the question and assumptions in advance and keeps the data private. They tried it on thirteen real datasets from science, policy, medicine and AI, and report that in several cases the evidence was strong under the stated assumptions.
- **Why it matters**: It applies the idea of machine-checked proofs, already used for pure mathematics, to the everyday question of whether a statistical result can be trusted. It is worth watching as a proposal, but the text alone does not show how broadly the approach would work outside the linear-model setting it covers.
- **Background needed**: - Hypothesis test: a method for asking whether data give evidence against a default claim (the "null hypothesis"), usually summarised by a p-value.
- p-value: the chance of seeing data at least this extreme if the null claim were true; small values are taken as evidence against it.
- e-value: a related measure of evidence that stays valid under flexible stopping and combining of results.
- Linear model: a model that predicts an outcome as a weighted sum of inputs (a "design matrix" holds those inputs).
- Finite-sample vs asymptotic: finite-sample results hold for the actual sample size; asymptotic ones (e.g. from the central limit theorem, CLT) only hold approximately for very large samples.
- Formal proof and Lean: a proof written in a language that a computer checks step by step, so errors cannot slip through.
- Bahadur-Savage theorem: a result showing that certain tests cannot be valid for all distributions with finite-sample guarantees unless extra assumptions are made.
- Lindley's paradox: a conflict in which a Bayesian and a classical test can give opposite conclusions on the same data. · level: research-level
- Matched keywords: Lean, formal proof

<details><summary>Original abstract</summary>

Progress in formalisation technology, such as Lean, has allowed advanced mathematical proofs to be confirmed mechanically by computers. As well as providing greater assurance around existing, human, mathematical proofs, an application of this technology is to validate mathematical proofs by AI. In this paper, we consider the corresponding problem of certifying statistical inference by AI. We focus on testing a parameter (or regression contrast) under the linear model. We propose a statistical protocol, proof-carrying hypothesis testing, in which an AI produces a test with a formal proof of validity against the specific null hypothesis, design matrix, and assumption class set by the scientist, who withholds the data. An important aspect of the design of the protocol is to confront major tensions and statistical paradoxes which are pertinent to this hypothesis testing problem, namely the Bahadur-Savage theorem, Lindley's paradox, and the notion that "all models are wrong". We demonstrate the protocol on thirteen datasets across science, policy, medicine and AI, with finite-sample p-values and e-values derived and machine-checked by AI, finding strong evidence in several cases under declared variance and error bounds. At those sample sizes, asymptotic p-values based on the CLT cannot be supported without further assumptions.

</details>

### [Gleaner: A Searchable Catalogue of What a Large AI-Written Proof Leaves Behind](https://arxiv.org/abs/2612.18066)
*Keyao Shen, Junzhe Shi, Yuan Gan* · `cs.AI` · arXiv:2612.18066v1 · relevance 0.15

- **In one sentence**: Gleaner is an open-source framework that turns a large AI-generated Lean proof into a searchable catalogue of its theorems, their reuse requirements, overlap with existing libraries, and downstream applied uses, reported here on the Riemann Hypothesis proof.
- **In plain words**: The paper concerns a very large computer-written proof of the Riemann Hypothesis, a famous open problem in number theory. That proof is about 17.4 million lines of code with no comments or index, so its useful results are hard to find. The authors built Gleaner, a tool that sorts the proof's roughly 81,000 catalogued theorems so researchers and AI assistants can search them and reuse the parts they need.
- **Why it matters**: As AI systems produce ever-larger proofs, much of the value may be locked inside them, and rediscovering known results wastes computing energy. The paper's claims are based on the authors' own reporting; whether this approach scales to other projects or changes research practice is not shown by the text.
- **Background needed**: - Formal proof: a proof written in code that a computer program (here Lean) checks step by step.
- Riemann Hypothesis: a long-standing unsolved conjecture about the distribution of prime numbers; the text describes a proof of it released in November 2026.
- Theorem: a precisely stated mathematical result that has been proven.
- Dependency analysis: working out which results rely on which others.
- Hadamard's inequality: a classical mathematical inequality, mentioned as used in post-quantum cryptography.
- Language model: an AI system that processes and generates text, used here to describe theorems in words.
- Open source: code that is publicly available for anyone to use and modify. · level: research-level
- Matched keywords: Lean

<details><summary>Original abstract</summary>

Artificial intelligence (AI) systems can now produce mathematical proofs millions of lines long, consuming substantial computational resources and energy. When the knowledge generated along the way remains inaccessible, future research risks wasting energy by repeating work that has already been done. The proof of the Riemann Hypothesis released in November 2026, written as code that the program Lean checks, illustrates this challenge: its first release contains 17.4 million lines and about 825,000 theorems, without source comments or a searchable index. We estimate that producing it used up to the annual electricity of about 160 US households. We introduce Gleaner, an open-source framework and release procedure that turns large AI-generated formal artifacts into searchable catalogues. Gleaner combines dependency analysis, the proof checker and language models to record what each theorem states, what its reuse requires, whether existing mathematical libraries already have it, and which applied fields rely on it. Releasers run it once; researchers and their AI assistants search the catalogue and reuse theorems with their proofs. Applied to the Riemann Hypothesis proof, Gleaner catalogues over 81,000 theorems, most of which can be taken out with their proofs. For the facts that 30 applied fields rely on, it reports whether the proof holds each one, and it finds some stated in full, such as Hadamard's inequality, used in post-quantum cryptography. With the catalogue, AI agents find most of the theorems they are asked for, more often than from the source with a search tool. By making knowledge recovery part of releasing AI-generated research, Gleaner aims to reduce redundant computation and turn individual scientific discoveries into cumulative knowledge for human researchers and future AI systems.

</details>

## Robotics and embodied AI

### [Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot](https://arxiv.org/abs/2612.18668)
*Thinker Team, Peng Gao, Jichao Jiao et al.* · `cs.AI` · arXiv:2612.18668v1 · relevance 0.17

- **In one sentence**: Thinker-RSI is a three-layer agentic control harness for humanoid robots that pairs a reasoning agent, a library of heterogeneous skills, and a real-time controller, with a dual-loop self-improvement mechanism evaluated in simulation and on a UBTECH humanoid.
- **In plain words**: The paper describes a software framework meant to let a humanoid robot plan tasks, choose and chain together physical skills, and get better over time from its own attempts. The system has a high-level reasoning layer, a set of skills, and a low-level real-time control layer. The authors report tests in several simulated benchmarks and on a real UBTECH humanoid robot, with claims about skill orchestration, adaptive execution, and improvement from experience.
- **Why it matters**: Getting robots to reason about a task and recover from failures, rather than only repeating a fixed motion, is a central open problem for general-purpose humanoids. The text does not give quantitative results in the excerpt provided, so how much the self-improvement loop actually helps is not yet clear from this description alone.
- **Background needed**: - Humanoid robot: a human-shaped robot with arms, legs, and a torso that must balance while moving.
- Vision-language-action (VLA) model: a neural network that takes camera images and language instructions and outputs robot actions.
- World-action model: a model that predicts what will happen after an action, used here to review actions before running them.
- Inverse kinematics: calculating the joint angles needed to place a robot's hand or limb at a target position.
- Loco-manipulation: combining walking or moving the body with using the hands to handle objects.
- Self-improvement loop: the system uses the results of its own attempts to adjust its strategies or its underlying models.
- Simulation benchmark: a standardized virtual test environment used to compare robot systems. · level: research-level

<details><summary>Original abstract</summary>

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

</details>

### [Imagine Beyond, Plan the Next: Future-Context Planning with Latent World Models](https://arxiv.org/abs/2612.18243)
*Zichen Ai, Shaobo Yang, Yuhao Sun et al.* · `cs.RO` · arXiv:2612.18243v1 · relevance 0.16

- **In one sentence**: Future Context Planning (FCP) guides a frozen latent world model's visual planning with predicted sparse future states and a separate subgoal solver, reporting gains over SAGE and H-JEPA on simulated manipulation and navigation tasks and 39/50 successful physical PushT trials.
- **In plain words**: Robots often need to plan long sequences of actions, but the models that predict what an action will do get less reliable the further ahead they look. This paper proposes a method that first imagines a few later states of the task, then uses those imagined states to pick a nearby next target and the actions that lead toward it. The authors report higher task success than the baselines they compared against in six simulated settings, and 39 of 50 successful trials on a physical pushing task.
- **Why it matters**: Long-horizon planning is a central difficulty for robots that act from camera images, so a way to keep short-term steps aligned with the final goal is relevant to that area. The text does not say how widely the method generalizes beyond the tested tasks, so its wider significance is uncertain.
- **Background needed**: - A world model is a learned system that predicts how the scene will change after an action, here inside a compressed "latent" representation rather than raw pixels.
- Visual planning means choosing actions by imagining their outcomes and scoring them against a goal.
- Model error accumulates when a predictor is run repeatedly over many steps, which is why long rollouts are hard.
- A subgoal is an intermediate target state that breaks a long task into smaller steps.
- Baselines named in the text: SAGE and H-JEPA are existing planning methods used for comparison.
- Success rates are reported on specific simulated benchmarks (Scene2, FourRoom at horizon H=100, PushT); the text gives no details on those setups beyond these names. · level: research-level

<details><summary>Original abstract</summary>

Latent world models support visual planning by predicting action consequences in compact representation spaces. In long-horizon tasks, longer action-conditioned rollouts accumulate model error, while matching a distant goal over a short horizon provides insufficient guidance for intermediate behavior. To guide planning with latent world models toward long-horizon task completion, we propose Future Context Planning (FCP), which uses predicted future context to generate locally executable subgoals consistent with subsequent task progress. A Future Context Generator jointly predicts sparse later states, and an independent Future-Guided Subgoal Solver holds them fixed to condition every velocity update that generates the next target. The frozen world model scores candidate action sequences against this target to select local actions. Observation feedback updates both stages after execution. Across six simulated manipulation and navigation settings, readout analyses show the predictive utility of future context, structural comparisons support decomposed solving, and executed trajectories connect these improvements to subsequent progress and task completion. For manipulation, FCP-Generated improves Scene2 success from 48.67% with SAGE, the strongest evaluated existing baseline, to 70.67%. For navigation on FourRoom at H = 100, FCP-True achieves 100% success compared with 26% for H-JEPA. FCP completes 39 of 50 physical PushT trials.

</details>

## Security and cryptography

### [Localizing Post-Quantum TLS Authentication Overhead in TLS 1.3: An Empirical Study for Migration Readiness](https://arxiv.org/abs/2612.17780)
*Md Tareq Hasan, Asif Alif, Khondokar Fida Hasan* · `cs.CR` · arXiv:2612.17780v1 · relevance 0.10

- **In one sentence**: A measurement study of seven post-quantum signature schemes inside TLS 1.3 over 802.11ac Wi-Fi and Bluetooth BR/EDR, finding that handshake overhead tracks the serialization time of the larger signature material on the constrained link rather than CPU cost or baseline round-trip time.
- **In plain words**: Encryption standards for secure internet connections are being updated to resist future quantum computers, but the new digital signatures are much larger than today's. This study asks where the extra cost really comes from: the processor, the basic network delay, or the time needed to send the bigger data over a slow link. The authors tested seven signature types over Wi-Fi and Bluetooth, and found that the slowdown mostly came from sending the extra data over the link, not from computation.
- **Why it matters**: It suggests that a device can pass a CPU-only test for post-quantum readiness and still be slowed down on a constrained connection, which matters for planning migrations of low-bandwidth devices. The text reports results only for this one testbed, so how far the findings generalize to other devices or networks is not established here.
- **Background needed**: - TLS 1.3: the protocol that secures most web and app connections; a "handshake" is the setup exchange at the start.
- Digital signature: proof of identity used during the handshake; today's schemes (like ECDSA P-256) are tiny, post-quantum ones are far larger.
- Post-quantum cryptography: methods designed to resist attacks from future quantum computers.
- SLH-DSA: a post-quantum signature scheme; the 192f variant is one of the largest tested here.
- Round-trip time (RTT): the delay for a message to go to a server and back.
- Bluetooth BR/EDR (Classic Bluetooth) and 802.11ac Wi-Fi: the two wireless links tested.
- Throughput and serialization: the rate at which bits can be pushed onto a link; big messages take time proportional to their size divided by that rate.
- R-squared: a measure of how closely a straight-line fit matches the data (1.0 is a perfect fit). · level: research-level

<details><summary>Original abstract</summary>

Over the past few years, post-quantum cryptography has moved from a research agenda into a standardization reality, and the discussion has shifted from whether migration is necessary to how deployed systems will absorb it. Because the replacement signatures are larger by orders of magnitude, migrating TLS authentication is widely assumed to be expensive. But where does that expense actually fall, on cryptographic computation, on baseline network latency, or on carrying the enlarged material across a constrained link? To answer this, this paper presents a measurement study spanning seven signature schemes across a 557-fold single-signature size range, from 64 B for ECDSA P-256 to 35,664 B for SLH-DSA-192f, over 802.11ac Wi-Fi and Classic Bluetooth BR/EDR, with 30 repetitions per configuration and per-handshake packet capture. Client and server CPU stay within 10 ms per handshake except for SLH-DSA-192f (48 ms); over Bluetooth, handshake duration rises from 0.12 s to 1.25 s and the non-client-CPU residual grows from 71% to 95% of the total. Baseline round-trip time cannot account for this, being a fixed property of a path. Instead, the time spent waiting inside the handshake grows by 7.65 ms per kilobyte carried ($R^2 = 0.999$ over all 48 signature-KEM pairings, SLH-DSA-192f included), matching the link's measured 0.75 Mb/s capacity rather than its 2.1 Mb/s nominal rate: the path is limited by serializing the enlarged material. On this testbed, a device can therefore pass a CPU-only readiness benchmark while substantial overhead still appears on its constrained path.

</details>

### [Argox: A Framework for Securing Large Language Models from Model Inversion Attacks](https://arxiv.org/abs/2612.18849)
*Mansi Krishnakant Modi, Robert Hortua Leal, Maryam Tanha et al.* · `cs.CR` · arXiv:2612.18849v1 · relevance 0.10

- **In one sentence**: Argox is an open-source, inference-time defense that screens incoming prompts with a council of five heterogeneous LLM evaluators whose threat scores are combined by an adaptive consensus rule, evaluated on a new 1,878-prompt multilingual benchmark.
- **In plain words**: Large language models can leak private information or be tricked by specially crafted prompts, such as attempts to pull out training data or hidden system instructions. This paper describes Argox, a filter that checks each incoming prompt before it reaches the model, asking five separate AI models to rate whether the prompt looks like an attack and then combining their answers. On the authors' own test set of 1,878 prompts in six languages, it reported 95.58% accuracy on benign prompts and no attack prompts labeled as safe.
- **Why it matters**: Most prior privacy defenses need retraining the model, which is often impossible for deployed commercial systems, so a filter that sits in front of a model is a practically relevant direction. The results come from the authors' own benchmark and have not been independently tested, so how well they hold up on real-world attacks is still open.
- **Background needed**: - Model inversion: an attack that tries to reconstruct private training data by querying a model.
- Training data extraction: getting a model to repeat memorized text, such as personal details.
- Prompt injection and jailbreaks: crafted inputs that try to override a model's safety rules or instructions.
- System prompt extraction: tricking a model into revealing its hidden operating instructions.
- Inference time: while the model is being used, as opposed to during training.
- Ensemble/council: several models vote or average their judgments to reduce the errors of any single one.
- Differential privacy and unlearning: training-time methods for limiting memorization of data. · level: intermediate

<details><summary>Original abstract</summary>

Large language models are increasingly vulnerable to privacy attacks at inference time, including model inversion, training data extraction, and prompt injection. Prior research on privacy attacks against LLMs has largely emphasized improving attack success, while practical defenses for deployed models remain limited. Existing mitigation approaches mainly rely on training-time techniques such as differential privacy, data filtering, or unlearning, which are often infeasible for proprietary or already deployed systems. This leaves a critical gap in real-world protection, as no unified inference-time framework currently detects privacy leakage by jointly monitoring multiple signals during generation. This paper presents Argox, an opensource framework for real-time protection of LLMs through a multi-evaluator council architecture that intercepts and classifies incoming prompts before they reach the target model. The system dispatches each prompt to a heterogeneous council of five independently trained LLMs, which return structured threat assessments that are aggregated through an adaptive consensus mechanism. When inter-model disagreement is high, the system applies outlier-robust filtering; when agreement is strong, it uses confidence-weighted averaging. To support systematic evaluation, we have created a multilingual benchmark dataset of 1,878 prompts spanning six languages, covering adversarial attack families such as model inversion, data exfiltration, jailbreak attempts, and system prompt extraction, alongside balanced benign samples. Experimental results show clear separation between benign and adversarial inputs, with 95.58% benign accuracy and no malicious prompts misclassified as benign. Performance is consistent across six languages, confirming multilingual robustness, while council disagreement in over 60% of prompts supports the need for multi-model aggregation.

</details>

## Algorithms and complexity

### [New Compilation Lower Bounds for Lineages](https://arxiv.org/abs/2612.18629)
*Stefan Mengel, Harry Vinall-Smeeth* · `cs.DB` · arXiv:2612.18629v1 · relevance 0.15

- **In one sentence**: The paper proves an unconditional exponential lower bound on the size of d-DNNF circuits representing conjunctive-query lineages, by exhibiting a lineage with a quadratic-size DNF whose equivalent d-DNNFs must be exponentially large, thereby separating DNF from d-DNNF.
- **In plain words**: The paper studies a database question: when can the record of why a database query returns an answer be stored in a compact, easy-to-compute form? Such a form would let researchers compute probabilities of query results efficiently. The authors show that, for queries that are not "hierarchical," no sufficiently general compact form exists, and they do this without relying on any unproven complexity assumption.
- **Why it matters**: The result settles a question that the text describes as open for over 25 years: whether DNF and d-DNNF circuit representations differ in size. It limits what "grounded inference," a common approach to probabilistic database query evaluation, can achieve in general. The text does not discuss practical impact beyond this theoretical boundary.
- **Background needed**: - Lineage: a formula recording which combinations of database facts make a query true.
- Conjunctive query: a basic database query built from "and" conditions over relations.
- Hierarchical query: a special class of queries known to have compact lineage representations.
- DNF (disjunctive normal form): a formula written as an OR of AND-terms; easy to write down, hard to compute probabilities for directly.
- Circuit: a network of logic gates; a d-DNNF is a restricted circuit type that allows efficient probability computation (weighted model counting).
- Circuit size lower bound: proof that any representation in a given class must be large.
- Unconditional vs. conditional: the latter relies on an unproven assumption (here FP ≠ #P); the former does not. · level: research-level

<details><summary>Original abstract</summary>

An important object in database theory is the lineage of a query over a database, which intuitively encodes information about why a query result is non-empty. In this paper we ask: for which conjunctive queries does this lineage have a polynomial sized representation as a d-DNNF circuit? One reason for studying this is that we can perform probabilistic query evaluation via weighted model counting on the lineage. Since the lineage is a DNF, for which weighted model counting is hard, a natural approach -- known as grounded inference -- transforms the lineage into a tractable circuit where weighted model counting can be done efficiently. The class d-DNNF is a very general such circuit class and includes classes such as OBDD and dec-DNNF, which have been previously studied in this setting. Thus, d-DNNF lower bounds show the limits of grounded inference. It is known from previous work that if a query is hierarchical then its lineage always admits polynomial sized circuit representations and that, assuming FP $\ne$ #P, no other query has this property. Our main result is to make the lower bound unconditional, by proving a circuit lower bound against d-DNNF. A major barrier to proving this result, was that no separation of DNF and d-DNNF was known. Indeed this has been an open question for over 25 years. Our main technical contribution is to break through this barrier by demonstrating a lineage which has a quadratic-sized DNF but such that any equivalent d-DNNF has exponential size.

</details>

### [Maximum-Ratio Augmentation on 0/1-polytopes](https://arxiv.org/abs/2612.18537)
*Antoine Deza, Sebastian Pokutta* · `cs.DS` · arXiv:2612.18537v1 · relevance 0.13

- **In one sentence**: The paper studies maximum-ratio augmentation for linear optimization over 0/1 vectors, giving an n^{3/2}/128 lower bound on the number of augmentation steps and an upper bound of 3n^2 ln n / 2, plus analogous approximate results with an augmentation oracle.
- **In plain words**: The paper looks at a step-by-step method for solving optimization problems where each choice is a yes/no decision (a vector of 0s and 1s), such as picking items under a set of rules. Each step moves to a better solution in a way that improves the objective as much as possible relative to the step's size. The authors build examples that need at least about n^{1.5}/128 steps, which is the first lower bound that grows faster than linearly, and they prove the method never needs more than roughly 3n^2 ln n / 2 steps.
- **Why it matters**: It narrows the gap between a known superlinear lower bound and an earlier, much looser upper bound of order n^4 for how many steps this method can take. Its relevance beyond the theory of this specific method is not stated in the text, so the wider impact is unclear.
- **Background needed**: - Linear optimization: maximizing a weighted sum c·x over a set S of feasible solutions.
- 0/1 vectors: solutions where each coordinate is 0 or 1, like include/exclude choices for n items.
- Augmentation: repeatedly moving from the current solution to a better one along an improving direction.
- Maximum-ratio augmentation: choosing steps that give the best improvement relative to step size.
- Big-O and superlinear bounds: n^{3/2} grows faster than n but slower than n^2; ln n is the natural logarithm.
- Coefficient reduction (Frank–Tardos): a technique that shrinks the numbers in the objective without changing which solutions are optimal.
- Augmentation oracle: a black-box subroutine that supplies an improving step when asked. · level: research-level

<details><summary>Original abstract</summary>

We study maximum-ratio augmentation (MRA) for $\max\{c\cdot x:x\in S\}$, where $S\subseteq\{0,1\}^n$. We construct instances requiring at least $n^{3/2}/128$ augmentations, providing the first superlinear lower bound for MRA. We then narrow the gap by showing that MRA makes at most $3n^2\ln n/2$ augmentations for $n\ge2$, improving the $O(n^4)$ upper bound obtained by combining the results of Schulz and Weismantel (2002) and Le Bodic, Pavelka, Pfetsch, and Pokutta (2018) with Frank-Tardos (1987) coefficient reduction. We show similar bounds for approximate MRA with an augmentation oracle.

</details>

## Programming languages and formal methods

### [Mutual Recursion on Values in a First-Order Probabilistic Language](https://arxiv.org/abs/2612.18722)
*Guillaume Baudart, Louis Mandel, Christine Tasson* · `cs.PL` · arXiv:2612.18722v1 · relevance 0.14

- **In one sentence**: The paper adds mutually recursive definitions with call-by-value evaluation to a first-order probabilistic language, giving a fixpoint operator under nested integrals that extends Staton's s-finite kernel semantics, and formalizes it in Rocq as a conservative extension of an existing development.
- **In plain words**: The paper studies how to give a precise meaning to programs that describe random processes, where several definitions refer to each other in a loop, and values are computed eagerly. The authors define a new recursion construct for this setting so that each random choice is made only once, and they show that a block of such mutually recursive equations behaves like a sequence of let-bindings whose order is decided at run time. The definitions were also checked in the Rocq proof assistant, a computer tool for verifying mathematical proofs.
- **Why it matters**: Probabilistic programming systems need well-defined meanings for recursion, and this work gives a formal account and a machine-checked version that builds on prior semantics. The text does not indicate practical applications or wider impact beyond the formal semantics, so its reach is best judged by specialists.
- **Background needed**: - Probabilistic programming: programs that make random draws and describe probability distributions.
- Recursion and fixpoints: definitions that refer to themselves; a fixpoint is a value that a recursive definition settles on.
- Mutual recursion: several definitions that refer to each other.
- Call-by-value: arguments are evaluated before being passed in, as in most common languages.
- Kernels and integrals: a kernel maps an input to a probability distribution over outputs; integrals average over those distributions.
- s-finite kernels: a technical class of kernels from Staton (2017) that keeps these constructions well behaved.
- Proof assistant (Rocq, formerly Coq): software used to write and check formal proofs.
- Conservative extension: a new version that agrees with the old one on everything the old one already covered. · level: research-level

<details><summary>Original abstract</summary>

In this paper we extend a first-order probabilistic language with mutually recursive definitions. Our goal is to define the semantics of this new construct with a call-by-value evaluation strategy. We propose a new recursion operator that naturally extends the s-finite kernel semantics of Staton (2017). The key idea is that the fixpoint is computed under nested integrals and random variables are thus only sampled once. We prove that a block of mutually recursive equations is equivalent to a sequence of dynamically scheduled let-bindings. We formalize our semantics in Rocq as a conservative extension of the formalization of the s-finite kernel semantics by Affeldt, Cohen, and Saito (2023).

</details>

### [Semantics and Hoare Logic for Gas-Aware Recursive Smart Contracts](https://arxiv.org/abs/2612.17901)
*Xiang Li, Xin Sun, Piotr Kulicki et al.* · `cs.LO` · arXiv:2612.17901v1 · relevance 0.13

- **In one sentence**: Gas-tracking denotational and operational semantics, plus a soundness- and relative-completeness-proved Hoare logic with separate normal and exceptional postconditions, for a TinySol-style core of Solidity with recursive methods defined as least fixed points.
- **In plain words**: This paper is about giving a precise mathematical meaning to a small core of the Solidity language used for Ethereum smart contracts, including the fuel ("gas") each step costs and what happens when a call fails. The authors define two such meanings in different styles, show they agree in a bounded-depth sense, and build a proof system (a Hoare logic) for checking contract properties. The text does not report empirical tests or real-contract case studies.
- **Why it matters**: Smart contracts run on a metered resource, so getting gas and failure behaviour formally right matters for reasoning about whether code can be trusted. The work may connect to verification tools for Solidity, though the text itself does not claim any such tool or deployment.
- **Background needed**: - Smart contracts: programs on a blockchain (Ethereum), written in languages like Solidity.
- Gas: a fee-like budget that each execution step consumes; running out causes failure.
- Operational semantics: defining meaning by stepwise execution rules.
- Denotational semantics: defining meaning as a mathematical function from inputs to outputs.
- Recursion via least fixed point: a recursive definition is treated as the smallest function satisfying its equation, approximated by finite unfoldings; Scott-continuity is the technical condition ensuring this works.
- Hoare logic: a proof system using pre- and postconditions ({P} code {Q}); here with separate conditions for normal and exceptional exits.
- Soundness and relative completeness: proofs only derive true statements, and all true statements are derivable given an oracle for side facts. · level: research-level

<details><summary>Original abstract</summary>

We develop denotational and operational semantics and a Hoare logic for a variant of TinySol, a core calculus for Solidity smart contracts. Both semantics track gas consumption and distinguish between normal and exceptional outcomes. Recursive methods are interpreted via the least fixed point of a Scott-continuous functional. A bounded-call correspondence theorem relates finite denotational approximations to operational call depth and establishes operational adequacy. The Hoare logic features separate normal and exceptional postconditions, and we prove its soundness and relative completeness using semantic weakest preconditions.

</details>

## Systems and networking

### [ReFlex: Verifying Real-World Distributed Systems in Rust through Refinement](https://arxiv.org/abs/2612.17672)
*Zihao Zhang, Zeyu Yang, Omar Chowdhury et al.* · `cs.DC` · arXiv:2612.17672v1 · relevance 0.16

- **In one sentence**: ReFlex is a Verus-based framework that proves optimized Rust distributed-system implementations refine their abstract state-machine specifications by reasoning over a ghost log of effects and decomposing global obligations into per-step contracts.
- **In plain words**: Software that is meant to be correct, such as a distributed database, is often checked against a simple abstract description of what it should do. Real systems speed things up with batching and asynchronous I/O, so their code no longer lines up step by step with that description, which makes the match hard to prove. This paper presents ReFlex, a method that records what the code actually does in a special log and checks that this log can be regrouped into a valid run of the simple description; the authors applied it to six real Rust systems.
- **Why it matters**: The paper reports that it found 48 bugs (34 of them new) in six real systems while keeping the parts a human must audit small (0.5-2.2% of proofs), and that the verified systems performed comparably to the originals. The text does not say how broadly the approach generalizes beyond these six systems.
- **Background needed**: - Formal verification: using mathematical proof to show software meets a specification, not just testing it.
- State machine: a model of a system as states and allowed transitions between them.
- Refinement: showing that a detailed implementation behaves like a simpler abstract specification.
- Distributed system: many computers coordinating over a network, such as replicated databases.
- Optimizations like batching (grouping work together), pipelining (overlapping steps), and asynchronous I/O (not waiting on slow input/output).
- Ghost log: extra bookkeeping that exists only for the proof and does not run in the final program.
- Verus: a verification tool for Rust programs.
- AI-assisted proving: using AI tools to help write parts of the proof. · level: research-level

<details><summary>Original abstract</summary>

State machine refinement is a classic approach to formally verifying distributed systems. Existing refinement-based verification techniques typically require implementations under verification to closely mirror the structure of their specifications. Real-world systems, however, routinely break this correspondence: performance optimizations such as batching, pipelining, and asynchronous I/O can spread one specification action across multiple steps in the code or combine multiple actions into one step, making refinement difficult to establish. We present ReFlex, a verification framework for proving that optimized distributed system implementations refine their abstract specifications, without forcing either to mirror the other's structure. ReFlex reasons over an implementation's semantic effects, using a specificational ghost log to record state updates and messages even when the effects of different actions are incomplete and interleaved. ReFlex establishes refinement through two global proof obligations: (1) the ghost log faithfully captures the implementation's execution effects, and (2) the recorded effects can be regrouped into a legal execution of the specification. To make these global obligations locally provable, ReFlex decomposes them into contracts on individual code steps and composes the resulting proofs across an execution. This decomposition enables AI-assisted proving while keeping the human audit surface small. We build ReFlex on Verus and use it to verify six real-world Rust systems across distributed databases, network stacks, peer-to-peer systems, and dataflow systems, where developers only need to audit 0.5-2.2% of proofs. During verification, we found 48 bugs (34 new), and the verified systems perform comparably to the originals.

</details>

### [TinyML: Applications, Algorithms, Co-design and Implementations](https://arxiv.org/abs/2612.17399)
*Omar Ghazal, Tousif Rahman, Rishad Shafik* · `cs.DC` · arXiv:2612.17399v1 · relevance 0.09

- **In one sentence**: This book chapter surveys the TinyML pipeline, from algorithm exploration and hardware-software co-design to custom and commercial edge-device implementations, comparing neural networks with the Tsetlin Machine and reviewing the scope and drawbacks of existing toolchains.
- **In plain words**: This is an overview chapter about running machine learning on very small, low-power devices instead of in large data centres. It walks through how such systems are built: picking suitable algorithms, adapting them to fit small hardware, and choosing or designing the chips and software tools that run them. It also asks whether a newer method called the Tsetlin Machine could be a practical alternative to standard neural networks.
- **Why it matters**: Keeping machine learning on the device can save energy, keep personal data local, and reduce network traffic, which matters for sensors, wearables and other Internet-of-Things hardware. The text is a survey and does not report new experimental results, so its value is as a guide to the current tools and trade-offs rather than as evidence that any one approach wins.
- **Background needed**: - Machine learning (ML): software that learns patterns from data, usually trained on powerful computers and then used to make predictions.
- Edge device: a small piece of hardware near where data is collected, such as a sensor or microcontroller, as opposed to a cloud server.
- TinyML: ML designed to run on such tiny, memory- and power-limited devices.
- Neural network: a widely used ML model made of layers of weighted connections; large ones need a lot of memory and compute.
- Co-design: designing the algorithm and the hardware together so each suits the other.
- Tsetlin Machine: a newer ML method that learns simple logical rules instead of numerical weights; the text presents it as an emerging alternative and does not give its performance here.
- Toolchain: a set of software tools that convert a trained model into code for a specific chip. · level: intermediate

<details><summary>Original abstract</summary>

Tiny Machine Learning (TinyML) is a subset of Machine Learning (ML) application deployment where design focus is placed on transitioning memory and compute intensive ML models, typically trained on the cloud in large data-centres, into resource constrained edge devices. The motivation for this transition is to enable better energy efficiency, preserve user data security and minimize network usage. This article explores the deployment of a TinyML application through a pipeline of algorithm exploration, co-design techniques to optimize these algorithms for edge devices, and custom and commercial implementations of edge device architectures. In particular the chapter focuses on current developments with Neural Network TinyML: Applications, Algorithms, Co-design and Implementations based approaches that offer state of the art performance and functionality as well as an emerging algorithm called the Tsetlin Machine to understand whether this recently proposed method ca be a suitable alternative. This algorithm-to-hardware approach is now developed into popular automation flows, libraries and toolchains; this chapter examines the scope, usability and drawbacks of these tools and platforms.

</details>

## Human-computer interaction

### [A wicked socio-technical problem: Compassionate AI in education - Design propositions for multi-agent systems and field evidence on students' expectations of compassionate AI](https://arxiv.org/abs/2612.17404)
*Peer-Benedikt Degen, Marit Kastaun, Matthias Soellner* · `cs.HC` · arXiv:2612.17404v1 · relevance 0.14

- **In one sentence**: A conceptual and qualitative study that treats compassionate AI in education as a wicked sociotechnical design problem, distinguishing compassion from empathy, sympathy and care, and proposing a vulnerability-aware multi-agent framework with a compassion-restraint gate.
- **In plain words**: The paper asks how an AI tutor or learning system should respond when students are uncertain, struggling, or emotionally strained, and when it should hold back. The authors define compassion as a bounded, action-focused response to someone's perceived vulnerability, rather than a feeling or a lasting relationship. Based on qualitative data from university students, they report that students wanted compassionate responses in moments of uncertainty or stress but found them unwelcome in routine or efficiency-focused tasks.
- **Why it matters**: Many AI learning tools are being built to sound warm and supportive, and this paper argues that more warmth is not always better, since over-intervention can undermine students' independence. The idea of a gate that decides when to respond with compassion may be useful for designers of AI in education and other high-stakes settings, though the text does not show how well the proposed framework works in practice.
- **Background needed**: - Empathy: feeling with someone; sympathy: feeling for someone; care: a sustained commitment to another's wellbeing. The paper contrasts compassion with these.
- Wicked problem: a design problem with competing goals and no single clean solution.
- Sociotechnical: involving both technology and the social context in which people use it.
- Multi-agent system: several software components that each handle part of a task and coordinate.
- Epistemic agency: a learner's ability to make their own judgments and decisions about what they know.
- Duty of care: the responsibility an educator or institution has for students' safety and wellbeing. · level: intermediate

<details><summary>Original abstract</summary>

The increasing integration of AI into education raises normative questions about how systems should respond to learners' uncertainty, struggle, and vulnerability. We examine compassionate AI not as an interactional style to maximise, but as a wicked sociotechnical design problem involving competing pedagogical demands. Focusing on education as a high-stakes domain marked by asymmetrical authority and a duty of care, we ask how compassion should be defined, bounded, and governed in AI-enabled learning systems. Conceptually, we distinguish compassion from empathy, sympathy, and care, defining it as a situational, action-oriented response to perceived vulnerability that is conditional and bounded rather than affective resonance or sustained relational commitment. Empirically, we draw on qualitative data from university students' expectations of compassionate AI. Learners expressed context-sensitive judgments: compassionate behaviour was considered appropriate in situations of uncertainty or emotional strain, but undesirable in routine, task-oriented, or efficiency-driven contexts. These findings highlight risks of over-intervention, emotional overreach, and reduced epistemic agency when compassion is applied indiscriminately. We therefore conceptualise compassion as a designable and governable system property and propose a vulnerability-aware, multi-agent framework based on selective rather than continuous affective responsiveness. A compassion-restraint gate conditions intervention on contextual cues and pedagogical goals. The paper reframes compassionate AI as a problem of interactional judgment and restraint, offering design principles for balancing efficiency, learner autonomy, and human-centred values in education and other high-stakes domains.

</details>

### [ALARMS: A Cognitive Multi-Agent Framework for Human-AI Symbiosis in Surveillance Decision-Making](https://arxiv.org/abs/2612.18773)
*Dominique Verdejo (CRESTIC), Eunika Mercier Laurent (CRESTIC), Bernard Riera (CRESTIC)* · `cs.HC` · arXiv:2612.18773v1 · relevance 0.11

- **In one sentence**: Proposes ALARMS, a modular multi-agent AI framework that maps Endsley's situational-awareness levels and the IDA macrocognition model onto specialized agents to support human operators in surveillance, with three domain scenarios offered as evaluation vehicles.
- **In plain words**: Watching screens for rare threats, such as city traffic cameras, security operations centers, or industrial control panels, is tiring, and people miss things over time. This paper proposes a design for AI that works alongside the human watcher instead of replacing them, so the person keeps their skills and judgment. The authors describe the design and its planned measures, but the text reports projected gains rather than tested results.
- **Why it matters**: Many monitoring jobs now lean on automated alerts, and the authors argue this can erode operator skill and encourage people to over-trust the machine. The framework is a design proposal that connects human-factors psychology to AI system architecture. Because the reported improvements are projections, its practical value remains to be shown.
- **Background needed**: - Situational awareness (Endsley's model): perceiving what is happening, understanding it, and predicting what comes next.
- Macrocognition (IDA model): how experts actually think through complex decisions in real settings.
- Vigilance decrement: the drop in attention over long periods of watching for rare events.
- Signal detection theory: a way to separate true signals from noise and to weigh misses against false alarms.
- Automation bias: over-reliance on automated suggestions. Deskilling: losing skills through disuse.
- Multi-agent system: several software components, each with a specific role, working together. · level: research-level

<details><summary>Original abstract</summary>

Despite cognitive limits in surveillance (vigilance decrement, signalnoise overload), current AI prioritizes automation over symbiosis, exacerbating deskilling, automation bias, and out-of-the-loop effects in high-stakes monitoring environments. Grounded in psychological modeling, we propose ALARMS (Analysis, Locutor, Anticipation, Risk Manager, Simulation)-a modular multiagent framework mapping Endsley's Situational Awareness (SA) levels and IDA macrocognition to specialized agents, while also drawing on Signal Detection Theory (SDT) and vigilance research. Each agent is formally mapped to a specific cognitive function: situation reconstruction (Analysis-SA Levels 1-2), cognitive mirroring and natural-language explanation (Locutor-SA Level 2), weak-signal and absence-of-normality detection (Anticipation-SA Level 3), probabilistic risk and decision support (Risk Manager-IDA decision stage), and scenario-based operator training (Simulation). Human-AI collaboration is operationalized through an explicit six-step interaction cycle and four measurable collaboration quality dimensions (SA gain, workload, trust calibration, task performance). ALARMS augments operators via cognitive mirroring, preventing deskilling and automation bias. Three domain scenarios (urban/transport, cybersecurity SOC, industrial SCADA) demonstrate the framework's humancentric design principles and serve as evaluation vehicles, with projected reductions in false-alarm rates (up to 40%), vigilance-sustained performance improvements (15-20% per training session), and significant reductions in detection latency and diagnosis error rate. These results suggest that cognitively grounded multi-agent architectures can shift surveillance AI from opaque oracle to symbiotic partner, preserving operator agency and long-term expertise. .

</details>

## Information theory

### [Error Rate Analysis of Coded Transmission over Deletion Channels with Applications to DNA Storage](https://arxiv.org/abs/2612.18351)
*Javad Haghighat, Tolga M. Duman* · `cs.IT` · arXiv:2612.18351v1 · relevance 0.13

- **In one sentence**: The paper derives bounds and approximations on the frame error rate of concatenated outer finite-state codes and inner marker codes over 4-ary channels with a fixed or random number of deletions, using a joint trellis that tracks two independent encoders and channels.
- **In plain words**: Some storage and communication channels lose symbols at random, so the receiver does not know which pieces of the message went missing. This paper gives a way to estimate how often whole blocks of data would be decoded wrongly under such losses, for a specific two-layer error-correcting design. The authors also show how to compute these estimates numerically and check them against simulations.
- **Why it matters**: DNA storage is one motivating application, where strands can lose letters during synthesis, storage, and sequencing, so estimating block error rates matters for designing codes. The text does not report how the method compares with other approaches, so its wider impact is uncertain.
- **Background needed**: - Deletion channel: a channel where some transmitted symbols silently disappear, so the receiver must work out alignment.
- Frame error rate: the fraction of whole data blocks (frames) that are decoded incorrectly.
- Concatenated code: an outer code (here a convolutional, finite-state code) combined with an inner code (a marker code that helps locate deletions).
- Marker code: known reference symbols inserted into the data so the receiver can re-synchronize after losses.
- Trellis diagram: a layered graph of states over time, used to compute decoding probabilities efficiently.
- 4-ary alphabet: each symbol is one of four values, matching the four DNA bases A, C, G, T. · level: research-level

<details><summary>Original abstract</summary>

We derive bounds and approximations on the frame error rate of coded transmission schemes over channels with a fixed number of deletions. We demonstrate how to numerically evaluate these bounds for a concatenated scheme comprising an outer finite-state code, e.g., convolutional code, and an inner marker code in the context of 4-ary transmission. To this end, we develop a trellis diagram that jointly tracks the behavior of two independent encoders and their corresponding independent channels. We also show how to extend this approach to channels with a random number of deletions. Numerical results validate the accuracy of the analysis and illustrate how code design choices affect error probability over deletion channels. While the focus is on 4-ary transmission motivated by applications such as DNA storage, the approach can be adapted to other input and output alphabets, other synchronization error channels, as well as to different error-correcting codes that are defined through trellis diagrams.

</details>

### [A converse result for empirical coordination in the finite-blocklength regime---Extended version](https://arxiv.org/abs/2612.18691)
*Olivier Massicot, Giulia Cervia, Ma\"el Le Treust* · `cs.IT` · arXiv:2612.18691v1 · relevance 0.10

- **In one sentence**: A converse (fundamental limit) bound for empirical coordination in the finite-blocklength regime, derived via the method of types and Lagrange-multiplier saddle-point arguments, which does not yet match the authors' earlier achievability result and is refined only to first-order asymptotics.
- **In plain words**: This paper studies how two parties, an encoder and a decoder, can make their chosen actions statistically match a target pattern while communicating only a limited amount over a channel, using a finite-length block of messages. The authors derive a lower-bound style limit on what is possible, using a mathematical counting tool (the method of types) and a standard optimization trick. Their bound does not yet match their earlier achievability result, and a refinement works to first order but not to the finer second-order behaviour.
- **Why it matters**: Finite-blocklength limits describe what is achievable with realistic, short codes, so sharper converse bounds help judge how close practical schemes are to optimal. The text also suggests the same Lagrange-multiplier view extends to classical rate-distortion, which may point toward a unified framework, though the text leaves this as a direction rather than a established result.
- **Background needed**: - Empirical coordination: agents choose actions whose joint statistics must match a target distribution.
- Finite blocklength: analysis of codes with a fixed, finite number of symbols rather than infinitely long ones.
- Converse vs. achievability: a converse is a limit no scheme can beat; an achievability result is a scheme that works.
- Method of types: counting technique that groups sequences by their empirical frequencies.
- Lagrange multipliers and saddle points: optimization tools used to turn constrained problems into tractable ones.
- Rate-distortion theory: the classical trade-off between compression rate and reconstruction error.
- First-order vs. second-order asymptotics: leading-term behaviour versus finer correction terms in code length. · level: research-level

<details><summary>Original abstract</summary>

Empirical coordination offers a way to understand how agents can coordinate actions under communication constraints. This paper investigates the finite-blocklength regime of this problem, where the encoder and decoder aim to produce a sequence of action pairs that is jointly typical with respect to a target distribution. Leveraging the method of types and the saddle-point property of Lagrange multipliers, we derive a converse result. The approach extends more broadly to classical rate-distortion, where it identifies tilted information with the Lagrange multiplier associated with the source constraint in the rate-distortion single-letter program, pointing toward a unified framework for converse results across coding problems. The resulting bound does not match our achievability result from our previous paper. To resolve this discrepancy, we apply the result to distribution subsets of the original typicality set of distributions. This refinement proves to be effective up to the first-order asymptotics, but fails to capture the second-order behavior accurately, leaving the question largely open.

</details>

## High-energy theory and gravity

### [Dissipation and Optimal Control of Black Hole Phase Transitions](https://arxiv.org/abs/2612.18096)
*Chao Wang, Zhi Yuan Li, Xuan Rui Chen et al.* · `hep-th` · arXiv:2612.18096v1 · relevance 0.17

- **In one sentence**: Applies optimal transport theory to overdamped Fokker–Planck dynamics of horizon-radius fluctuations in RN–AdS black holes to find time-dependent pressure and electrostatic potential protocols that minimize entropy production during a van der Waals-like phase transition.
- **In plain words**: The paper studies how a charged black hole in anti-de Sitter space can be moved from a metastable state to the globally stable one as smoothly as possible, with little wasted energy. The authors treat the black hole's horizon size as a jittery quantity described by a diffusion equation and use a mathematical method for finding the cheapest way to reshape a probability distribution over time. Under a local Gaussian approximation they derive the required time-dependent pressure and electric potential analytically, and they report that the transition cannot be instantaneous while keeping temperature and pressure positive.
- **Why it matters**: It connects the thermodynamics of black holes with the general question of minimizing dissipation in finite-time processes, a topic also studied in stochastic thermodynamics of small systems. The text does not show how far the framework extends beyond this model, so its wider significance is uncertain.
- **Background needed**: - Black holes can be assigned thermodynamic properties such as temperature, pressure and entropy.
- Reissner–Nordström–AdS black holes carry electric charge and sit in a space with negative cosmological constant; their thermodynamics can mimic a van der Waals liquid–gas transition.
- A metastable state is locally stable but not the lowest-free-energy state; the system must cross a barrier to reach the stable state.
- Entropy production measures the irreversible loss in a non-equilibrium process; minimizing it means making the process as close to reversible as possible.
- Overdamped Fokker–Planck dynamics describes random motion with friction, governed by an equation for the probability distribution over time.
- Optimal transport asks for the least-cost way to move one probability distribution into another over a given time. · level: research-level

<details><summary>Original abstract</summary>

Reducing dissipation in finite-time evolution is a key issue in nonequilibrium thermodynamics. For Reissner--Nordstr\"om Anti-de Sitter (RN--AdS) black holes, studies of the van der Waals-like transition focus on barrier crossing, leaving open the question of how to minimize entropy production. We address this by applying optimal transport theory to the overdamped Fokker--Planck dynamics of horizon radius fluctuations to determine the optimal evolution. Under a local Gaussian approximation, the required time-dependent pressure and electrostatic potential can be derived analytically. Varying these parameters guides the black hole from the metastable phase to the globally stable phase through the supercritical region. Furthermore, maintaining a positive Hawking temperature and pressure constrains the transition duration, excluding an instantaneous process. By establishing physical bounds on entropy production and transition speed, this work provides a systematic approach to optimizing nonequilibrium black hole phase transitions.

</details>

### [General Relativity is Rigid](https://arxiv.org/abs/2612.17592)
*Bruce A. Bassett* · `gr-qc` · arXiv:2612.17592v1 · relevance 0.16

- **In one sentence**: The paper claims three proofs of the shearfree conjecture in General Relativity: every shearfree perfect fluid with a barotropic equation of state (pressure a function of density) and nonzero rho+p must satisfy Θω_a = 0 at every event, where Θ is expansion and ω_a is vorticity.
- **In plain words**: The question is whether a rotating, pressurized fluid ball can expand while keeping its shape perfectly round, a motion that Newtonian gravity allows but Einstein's general relativity is conjectured to forbid. The authors state that they give three proofs of the full conjecture: such a fluid cannot both expand and spin at the same time. The summary text does not give the detailed steps of the proofs.
- **Why it matters**: The conjecture has been open for over fifty years, so a complete proof would settle a long-standing question about how fluids behave in general relativity. Its link to cosmology and astrophysics (for example, models of expanding or rotating stars and universes) is plausible but is not spelled out in the text, and I have not verified the proofs.
- **Background needed**: - General Relativity: Einstein's theory in which gravity is the curvature of spacetime; Newtonian gravity is its simpler predecessor.
- Perfect fluid: an idealized fluid with no internal friction or viscosity, described by density rho and pressure p.
- Barotropic equation of state: pressure depends only on density, p = p(rho).
- Shear: a distortion that changes a fluid element's shape without changing its volume; shearfree means no such distortion.
- Expansion (Θ): the rate at which a fluid volume grows or shrinks.
- Vorticity (ω_a): the local spinning or swirling of the fluid.
- Conjecture: a claim believed likely true but not yet proven. · level: research-level

<details><summary>Original abstract</summary>

A spinning ball of pressured fluid can expand while staying spherical in Newtonian gravity. The shearfree conjecture -- open for over five decades -- claims that this is not possible in General Relativity. We provide three proofs of the full conjecture, which states that every shearfree ($\sigma_{ab} = 0$) perfect fluid with barotropic equation of state $p=p(\rho)$ and $\rho+p\ne0$, must obey $\Theta\omega_a=0$ at every event, where $\Theta$ and $\omega_a$ are the expansion and vorticity. The main obstruction to a proof lay in the fact that successive differentiations of the shear-free constraints introduce ever higher derivatives of $p(\rho)$, leaving no clear way to close the system at finite order. The proofs here circumvent this obstruction via a moving algebraic fold, spatiotemperal integrability at equal density and conserved circulation.

</details>

## Statistical physics

### [Statistical mechanics of the Krebs cycle reversal](https://arxiv.org/abs/2612.18089)
*Sahraoui Chaieb, Romain Attal* · `cond-mat.stat-mech` · arXiv:2612.18089v1 · relevance 0.12

- **In one sentence**: The paper models the Krebs (tricarboxylic acid) cycle as a driven open autocatalytic ring and argues that its reversal by elevated CO2 is a smooth crossover rather than a nonequilibrium phase transition, using large-deviation convexity, a uniqueness proof, and a parameter sweep.
- **In plain words**: The Krebs cycle is a chain of chemical reactions inside cells that can run forward or in reverse, and raised CO2 can seem to flip it abruptly. This paper asks whether that flip is a sharp, switch-like phase transition, as one might see when water freezes, or a gradual change. Using a simplified model of the cycle as a ring with feed, leakage and a reducing drive, the authors report that the steady state is unique and that a numerical sweep found no hysteresis, so they conclude the reversal is a smooth crossover.
- **Why it matters**: It addresses whether an apparently switch-like biochemical reversal needs a special transition mechanism or can arise from ordinary smooth dynamics, a question relevant to metabolism and nonequilibrium statistical physics. The text is a theoretical model only, so its relevance to real cells is not established here.
- **Background needed**: - Krebs (tricarboxylic acid) cycle: a ring of reactions in cells that processes fuel molecules; it normally runs oxidatively but can run in reverse (reductively).
- Nonequilibrium steady state: a system kept running by a continuous external supply of energy or material, so it reaches a balance without being at thermal equilibrium.
- Phase transition vs. crossover: a phase transition is an abrupt change (like boiling) with possible coexistence and hysteresis; a crossover is a smooth change with no sharp boundary.
- Order parameter: a quantity that is zero on one side of a transition and nonzero on the other; here the cycle current.
- Large-deviation rate function: a mathematical tool describing how unlikely fluctuations of a quantity are; its convexity is used in the argument.
- Hysteresis: the system's state depends on its history, a hallmark of switch-like behavior.
- Autocatalytic: a process whose products speed up its own production. · level: research-level

<details><summary>Original abstract</summary>

A driven chemical cycle can reverse its direction of circulation. We ask whether this reversal is a nonequilibrium phase transition, with the cycle current as the order parameter. An example is the tricarboxylic acid (Krebs) cycle, whose reversal by elevated \COtwo{} can appear switch-like. We model the cycle as an open autocatalytic ring with feed, leakage and a reducing drive. At fixed rates, the convexity of the large-deviation rate function excludes the coexistence of states with opposite cycle currents. This conclusion holds at any coupling strength when a stable slow variable is eliminated adiabatically. Each reductive turn adds one intermediate to the ring. At steady state, the cycle therefore runs reductively when leakage exceeds the feed and oxidatively when the feed exceeds leakage. We prove that the steady state is unique at fixed drive, and a numerical parameter sweep finds a single steady state and no hysteresis. In this model, the reversal is a smooth crossover, not a phase transition. The reaction currents change sign in succession, and the \COtwo{} level at which the cycle current vanishes scales as the $-3/2$ power of the reducing drive.

</details>

### [The $\phi^4$ model with anisotropic quenched disorder](https://arxiv.org/abs/2612.18846)
*Asad Mahdi, Dhrubaditya Mitra* · `cond-mat.dis-nn` · arXiv:2612.18846v1 · relevance 0.08

- **In one sentence**: A replica renormalization-group study of the Landau-Ginzburg φ⁴ model with an anisotropic (direction-dependent) vector quenched disorder that has a finite correlation length, working at one-loop order and reporting beta equations and fixed points in three dimensions.
- **In plain words**: This paper studies a standard model of how a material's order changes near a phase transition, but with a random, frozen "disorder" that favours some directions over others. The authors use a mathematical zoom-out technique (replica renormalization group) to see how the model behaves at different length scales. They report that, at one-loop accuracy, the disorder can settle at a nonzero value in three dimensions, and they suggest the transition may be first order.
- **Why it matters**: Disorder that breaks symmetry can change the nature of phase transitions, so the result bears on how real disordered materials order. The text does not show how the first-order suggestion was checked, and the approximation is limited to one loop, so the conclusion should be treated as tentative.
- **Background needed**: - Phase transition: a change in a system's state, such as magnetisation appearing as a material cools.
- φ⁴ (phi-four) model: a standard field theory of ordering, where a field has a quartic (fourth-power) self-interaction.
- Quenched disorder: random features fixed in place (like impurities) that do not evolve on the timescale of the system's fluctuations.
- Anisotropic: depending on direction, as opposed to the same in every direction.
- Renormalization group: a method that tracks how a model's effective parameters change with length scale; fixed points are scale-independent states.
- Replica method: a trick for averaging over random disorder by using several copies of the system.
- One-loop order: a first-level approximation in a perturbative calculation.
- Relevant direction: a parameter whose influence grows at large scales, so it must be tuned to reach a given fixed point.
- First-order transition: an abrupt change, with latent heat, rather than a smooth one. · level: research-level

<details><summary>Original abstract</summary>

We consider the Landau-Ginzburg $\phi^4$ model with a vector quenched disorder that breaks isotropy, which is statistically restored after self-averaging. We assume that the disorder has a characteristic correlation length. We use replica renormalization group (RG) techniques to study this model. We find that at one loop order additional relevant quartic operators appear. After including these operators in RG scheme, limiting our calculations to one loop, we find a set of beta equations in six dimensional space of parameters. In three physical dimensions these beta equations have two fixed point, one Gaussian, with zero noise and one interacting fixed point where the quenched disorder is non-zero. The interacting fixed point is not accessible by usual epsilon expansion from the Gaussian fixed point in four dimensions. The Gaussian fixed point has three relevant directions while the interacting fixed point has four relevant directions. This suggests that our model has a first order phase transition.

</details>

## Condensed matter

### [Dynamical freezing in static strongly interacting spin systems](https://arxiv.org/abs/2612.18105)
*Ling-Zhi Tang, Rui-Jie Chen, Qi Xie et al.* · `quant-ph` · arXiv:2612.18105v1 · relevance 0.16

- **In one sentence**: A static, strongly interacting one-dimensional transverse-field XXZ spin chain (and other spin models and a 2D case) shows dynamical freezing of Néel-state magnetization at a tunable field, where the two-state doublet gap closes and tunneling interferes destructively.
- **In plain words**: The paper studies how a chain of tiny magnets (quantum spins) can have its evolution stopped, or "frozen," without any time-varying drive. A strong interaction locks the system into two alternating patterns, and at a specific tunable field the ways it could hop between them cancel out, so the magnetization stops changing. The authors develop a theory for where this happens and show that, near that point, the time-averaged staggered magnetization shows a sharpening resonance that could be used to sense small local fields.
- **Why it matters**: Most interacting quantum systems heat up and forget their starting state, so a way to control dynamics with a static field is of interest for quantum simulation and sensing. The text supports the claim of a new, time-independent route distinct from known Floquet (periodically driven) freezing, but its practical impact for sensing is not assessed here.
- **Background needed**: - Spin: a quantum magnetic moment, here treated as an up/down switch on each site of a chain.
- Néel state: an alternating up-down-up-down pattern of spins.
- Transverse-field XXZ chain: a standard model of coupled spins with a sideways magnetic field that drives flips.
- Tunneling/virtual paths: the system can hop between patterns by intermediate steps that quantum mechanics allows even if they cost energy.
- Doublet gap: the energy splitting between two nearly degenerate states; when it closes, the two states mix fully.
- Coherent destruction of tunneling: interference between hopping paths cancels the net transfer, so the state stays put.
- Floquet system: one whose Hamiltonian is periodically driven in time; the new effect is contrasted with freezing in such systems.
- Staggered magnetization: the alternating spin pattern's strength, used as the order measure.
- Sinc-like resonance: a peaked response shaped like sin(x)/x, which narrows as the measurement time grows. · level: research-level

<details><summary>Original abstract</summary>

Interacting quantum many-body systems typically thermalize and erase initial-state memory, making coherent control of their dynamics a central challenge. Here we uncover a type of dynamical freezing phenomenon in static, strongly interacting spin systems, in sharp contrast to the known emergent-symmetry-induced dynamical freezing in Floquet systems. A strong Ising interaction isolates two N\'eel states, and the coherent destruction of tunneling among virtual paths freezes their magnetization dynamics at a tunable field, where the doublet gap closes. For the one-dimensional transverse-field XXZ chain, we develop an effective perturbation theory on the freezing point and its scaling properties, compared with those determined from the doublet gap and frozen dynamics. Near the freezing point, we demonstrate that a sinc-like resonance in the time-averaged staggered magnetization sharpens with the integration time, enabling the dynamical-freezing-based sensing of local fields. Furthermore, we verify this dynamical freezing phenomenon under various spin Hamiltonians and in two dimensions. These results establish an interaction-assisted, time-independent route to freezing and controlling nonequilibrium quantum many-body dynamics.

</details>

### [Anyon-induced magnetic order: magnetization plateau transitions from chiral spin liquids](https://arxiv.org/abs/2612.18673)
*Mao Koike, T. Senthil, L. Shackleton* · `cond-mat.str-el` · arXiv:2612.18673v1 · relevance 0.15

- **In one sentence**: Theoretical study of how a chiral spin liquid in a magnetic field can develop transverse magnetic (Néel-type) order once a finite density of its spin-carrying semion excitations is present, modeled with Chern–Simons field theory and supported by DMRG numerics on a square-lattice model.
- **In plain words**: The paper asks what happens to an exotic quantum magnet, a "chiral spin liquid," when a magnetic field is turned up and fills it with its emergent particles, called semions. The authors argue that enough of these particles can make the material order magnetically, much as charged particles can induce superconductivity in an analogous setting. They support this with a large-scale numerical simulation of a model magnet on a square lattice, which the text describes as evidence rather than proof.
- **Why it matters**: It proposes a mechanism by which a quantum liquid with fractional excitations could turn into an ordered magnet at finite field, which connects spin liquids to ordering transitions. The text does not indicate its broader impact, and the support is numerical evidence on a specific model, so its generality is unclear.
- **Background needed**: - Spin: a tiny quantum magnetic moment carried by electrons or other particles in a material.
- Spin liquid: a quantum magnetic state with no ordered pattern of spins, even at very low temperature.
- Chiral spin liquid: a spin liquid that breaks mirror symmetry and carries edge currents and fractional excitations.
- Anyons and semions: emergent particles in 2D systems that are neither bosons nor fermions; semions pick up a half-step phase when exchanged.
- Magnetization plateau: a range of applied field over which the magnetization stays constant.
- Chern–Simons gauge field: a topological field theory describing anyons.
- Néel order: a pattern where neighboring spins alternate direction.
- DMRG (density matrix renormalization group): a numerical method for simulating quantum systems in one or two dimensions.
- Structure factor: a measure of how spin correlations appear in scattering experiments. · level: research-level

<details><summary>Original abstract</summary>

We study the fate of a chiral spin liquid in a magnetic field, which acts as a chemical potential for its spin-carrying semion excitations. We show that a finite density of semions can induce transverse magnetic order, providing a magnetic analogue of anyon-induced superconductivity. The transition is described by two species of nonrelativistic fermions coupled to a level-two Chern--Simons gauge field, and the two-semion continuum gives a square-root onset in the spin structure factor. We examine how lattice symmetries constrain the magnetic ordering pattern and how interlayer couplings affect the transition. Density matrix renormalization group calculations on a square-lattice spin model give evidence for transverse N\'eel order at finite polarization, supporting anyon-induced antiferromagnetism.

</details>

## Particle physics

### [Exploring the Phase Diagram with Lattice QCD](https://arxiv.org/abs/2612.18300)
*Jana N. Guenther* · `hep-lat` · arXiv:2612.18300v1 · relevance 0.17

- **In one sentence**: A review of recent lattice-QCD progress on the QCD phase diagram, focusing on finite-density thermodynamics, fluctuations and correlations of conserved charges, and deconfinement observables.
- **In plain words**: This is an overview of computer simulations that study how matter made of quarks and gluons behaves under extreme heat and pressure, such as in the early universe or in heavy-ion collisions. The text says recent work has produced more precise calculations of thermodynamic quantities and of how conserved charges fluctuate. The summary gives only a broad outline, so the specific findings are not stated here.
- **Why it matters**: Understanding the phase diagram of strongly interacting matter helps explain how the universe's first microseconds cooled and what happens in particle collisions at large accelerators. The text does not give specific results, so its wider impact is not something it establishes.
- **Background needed**: - QCD (quantum chromodynamics) is the theory of quarks and gluons, the particles that make up protons and neutrons.
- A phase diagram maps the states matter takes on (for example, a fluid of free quarks versus bound particles) as temperature and density change.
- Lattice QCD is a method that approximates the theory by running simulations on a discrete grid of points in spacetime.
- Conserved charges are quantities such as baryon number that cannot be created or destroyed; their fluctuations serve as probes of the phase transition.
- Deconfinement is the transition in which quarks stop being locked inside particles like protons.
- The text is a short abstract only, so it provides no numbers or detailed methods. · level: research-level

<details><summary>Original abstract</summary>

The lattice-QCD exploration of the QCD phase diagram has advanced considerably in recent years through increas- ingly precise calculations of thermodynamic observables and fluctuations of conserved charges. These developments have improved our understanding of strongly interacting matter at finite temperature and density and provided new insights into the QCD transition region. This overview summarizes recent progress in lattice-QCD studies of the phase diagram, with emphasis on finite- density thermodynamics, fluctuations and correlations of conserved charges, and deconfinement observables.

</details>

### [Dark Matter Polytonality: Signatures of Fractional Self-Interacting Dark Matter on Halo Structure](https://arxiv.org/abs/2612.17819)
*Shahed Shayan Arani, Sandip Roy, Ethan O. Nadler* · `astro-ph.CO` · arXiv:2612.17819v1 · relevance 0.16

- **In one sentence**: The paper proposes fractional self-interacting dark matter (fSIDM), where only a fraction of the dark matter self-interacts, derives a modified Jeans equation for this two-component system, validates it against two-species N-body simulations, and recasts Draco dwarf galaxy core constraints into a two-dimensional bound on the self-interacting fraction and cross section.
- **In plain words**: Dark matter is thought to make up most of the mass of galaxies, and it is usually assumed to be either fully collisionless or fully self-interacting. This paper considers a middle case in which only some fraction of the dark matter particles bump into each other, while the rest pass through unaffected. The authors work out the equations for this mixed system, check them against computer simulations that track two kinds of particles, and use the inner density of the Draco dwarf galaxy to set limits on how large that fraction and the interaction strength can be.
- **Why it matters**: Most self-interacting dark matter studies assume every dark matter particle interacts, so allowing only a fraction to interact widens the range of possible galaxy inner profiles and the limits placed on interaction strength. The text reports simulation agreement at the roughly 10% level and a conservative constraint, but its relevance to real observations and to multi-component dark sectors is not established beyond these reported results.
- **Background needed**: - Dark matter: invisible matter that makes up most of a galaxy's mass, felt only through gravity.
- Cold dark matter (CDM): the standard model in which dark matter particles do not collide with each other; it predicts dense central "cusps" in galaxies.
- Self-interacting dark matter (SIDM): dark matter particles can scatter off each other; over time the centre can thermalise into a flatter "core".
- Cross section per unit mass (σ/m): a measure of how strongly particles scatter, per unit of their mass.
- Density profile and logarithmic slope: how density changes with distance from the centre; a slope of -1 is a cusp-like profile, shallower values indicate cores.
- Jeans equation: a standard equation linking density, velocity spread and gravity in a self-gravitating system.
- N-body simulation: a computer simulation that tracks many individual particles under gravity.
- Draco: a small satellite galaxy of the Milky Way used to test dark matter models. · level: research-level

<details><summary>Original abstract</summary>

Many dark matter (DM) theories allow for non-gravitational interactions between DM particles. Such self-interacting dark matter (SIDM) models are a compelling alternative to collisionless, cold dark matter (CDM). SIDM models are typically characterized by a cross section per unit mass $\sigma/m$, which determines whether inner DM halos thermalize into constant-density cores or retain CDM-like cusps. However, theories of multi-component dark sectors motivate a more general formulation. Here, we propose that a fraction $f_{\rm SIDM}$ of the DM self-interacts appreciably on halo scales, while the remainder is collisionless; we refer to this scenario as fractional self-interacting dark matter (fSIDM). We study the case where the SIDM & CDM species do not appreciably interact with each other and the SIDM component remains in the core-forming phase of gravothermal evolution. We derive the Jeans equation governing fSIDM systems, accounting for the adiabatic gravitational backreaction between the SIDM & CDM components. We validate our predictions against novel two-species $N$-body simulations run with GIZMO, finding that halo density and velocity dispersion profiles agree at the $\lesssim 10\%$ level. We show that inner halo structure is sensitive to both $f_{\rm SIDM}$ and $\sigma/m$. In particular, for $f_{\rm SIDM} \lesssim 0.6$ ($f_{\rm SIDM} \gtrsim 0.6$) the logarithmic slope of the total density profile at $100~\mathrm{pc}$ is steeper (shallower) than $-1/2$; thus, varying $f_{\rm SIDM}$ yields inner density profiles that smoothly interpolate between cored and cuspy solutions. Using this framework, we recast an SIDM bound from the inner density of the Draco dwarf galaxy into a conservative two-dimensional fSIDM constraint, finding that upper limits on $\sigma/m$ from core formation vanish for $f_{\rm SIDM} \lesssim 0.4$ at $95\%$ confidence.

</details>

## Nuclear physics

### [Thermal dilepton production rate at next-to-leading order in the quark-gluon plasma](https://arxiv.org/abs/2612.18016)
*Shouxing Zhao, Min He* · `nucl-th` · arXiv:2612.18016v1 · relevance 0.13

- **In one sentence**: A next-to-leading-order perturbative calculation of thermal dilepton (lepton-pair) production rate at finite spatial momentum in the quark-gluon plasma, recast in a microscopic kinetic scattering picture using tree-level amplitudes, with infrared divergences shown to cancel.
- **In plain words**: This paper computes how often a hot soup of quarks and gluons, like the matter that filled the early universe and is recreated in heavy-ion collisions, produces pairs of electrons or muons. The authors carry the calculation one order beyond the simplest approximation, including both real extra emissions and virtual quantum corrections. They reorganize these pieces as ordinary particle-scattering processes, and report that their numerical results agree with earlier results obtained by a different mathematical method.
- **Why it matters**: Dilepton rates are used as a clean probe of the temperature and internal state of the quark-gluon plasma, so a more accurate rate matters for interpreting experiments. The main value claimed is an independent check of a previous NLO result plus a more transparent microscopic picture; the text does not show broader consequences beyond this.
- **Background needed**: - Quark-gluon plasma (QGP): a very hot state of matter in which quarks and gluons are no longer bound into protons and neutrons.
- Dilepton production: a virtual photon created in the plasma decays into a lepton and antilepton pair; the rate of this is a probe of the plasma.
- Perturbative expansion in the strong coupling (alpha_s): calculations are organized by powers of how strongly quarks and gluons interact; leading order (LO) is the simplest term, next-to-leading order (NLO) adds one more power.
- Real vs. virtual corrections: real ones are extra particles actually emitted; virtual ones are quantum loop effects that do not emit particles on their own.
- Infrared divergence: a mathematical infinity from very soft or collinear particles, here removed by giving the gluon a small fictitious mass and checking that infinities cancel.
- Spectral function: a quantity describing how the plasma responds to a probe at given energy and momentum.
- Imaginary-time formalism: a standard mathematical method for finite-temperature field theory, used in the earlier results being compared against. · level: research-level

<details><summary>Original abstract</summary>

We present a next-to-leading-order (NLO, $\mathcal{O}(\alpha_s)$ in the strong coupling) perturbative calculation of the thermal dilepton production rate at finite spatial momentum in the quark-gluon plasma from the perspective of a microscopic kinetic scattering approach. Supplementing the real NLO contributions from standard tree-level diagrams, we identify a type of virtual NLO contributions to the rate arising from the interferences between the $2\to1$ leading-order (LO) diagram and its one-loop vertex/self-energy corrections. These virtual diagrams are then "cut" into $3\to2$ scattering amplitudes and thereby the interferences are recast to the full tree level. Both real and virtual NLO contributions are thus formulated in terms of tree-level amplitudes that are evaluated with pure vacuum Feynman rules, while the medium effects are all taken care of by appropriate thermal factors, making the microscopic dilepton production mechanism physically rather transparent. The involved infrared divergences, which are regulated by introducing a fictitious gluon mass, are explicitly demonstrated to cancel out between real and virtual contributions, yielding the infrared-finite NLO rates expressed in terms of two-dimensional integrations over parton energies. Our numerical results for the electromagnetic spectral function and dilepton production rate show good agreement with previous results obtained within the imaginary-time formalism of thermal field theory. This work provides an independent verification of the NLO thermal dilepton production rate and elucidates its underlying microscopic production mechanism via elementary scattering processes.

</details>

### [Probing high-mass hyperon resonances with the $K^{-}p \to \bar{K}_{2}^{*0}(1430)n$ reaction](https://arxiv.org/abs/2612.18164)
*Xiao-Yun Wang, Jing Zhang* · `nucl-th` · arXiv:2612.18164v1 · relevance 0.07

- **In one sentence**: An effective-Lagrangian study of K⁻p → K̄₂*⁰(1430)n that fits cross-section and polarization data to test whether four candidate high-mass hyperon resonances have J^P = 1/2⁻ or 3/2⁺, with spin-density matrix elements and a 2→3 Dalitz extension.
- **In plain words**: Physicists studied a particle collision in which a negatively charged kaon hits a proton and produces a K-bar tensor meson and a neutron. They asked whether short-lived, heavy cousins of the proton (hyperon resonances) appear along the way, and which spin patterns they must have. The authors fit a model to existing measurements and report that the total rate is better described when these intermediate particles are included, while the spin-related measurements differ between the two spin options tested.
- **Why it matters**: The text suggests that polarization measurements, not just total rates, could help pin down the spin of these heavy resonances, which is useful for mapping the spectrum of such particles. The authors also say the existing data are too imprecise to settle the question, so the conclusions depend on future, more precise measurements.
- **Background needed**: - Hyperons are heavier relatives of protons and neutrons that contain a strange quark; resonances are very short-lived excited states seen as bumps in measured data.
- Spin-parity J^P describes a particle's intrinsic spin (J) and its parity (P, how it behaves under mirror reflection); the paper compares 1/2⁻ and 3/2⁺ options.
- The effective Lagrangian approach models a reaction using exchanged particles and coupling strengths, rather than solving the full theory.
- s-channel and t-channel refer to two ways the exchanged particle can appear in the diagram; t-channel exchange dominates at forward scattering angles here.
- Cross section is the effective target area for a reaction; spin-density matrix elements (SDMEs) describe how the spins of produced particles are aligned, which is what polarization data probe.
- A 2→3 Dalitz analysis considers three-body final states, where the energy-sharing pattern is plotted. · level: research-level

<details><summary>Original abstract</summary>

In this work, we employ an effective Lagrangian approach to examine the production mechanism of the reaction $K^{-}p \to \bar{K}_{2}^{*0}(1430)n$ and the role of intermediate high-mass hyperon resonances. Specifically, by performing a combined fit to the cross-section and polarization data for this reaction, we investigated two alternative scenarios with a common spin-parity assignment, $J^P=1/2^-$ or $J^P=3/2^+$, for all four candidate resonances, namely $\Sigma(3000)$, $\Sigma(2620)$, $\Sigma(2455)$, and $\Lambda(2585)$. We also calculate the spin-density matrix elements (SDMEs) of the final-state tensor meson. Finally, we extend the $2\to2$ scattering process to a $2\to3$ Dalitz analysis. Our results show that including the $s$-channel resonances improves the description of the measured total cross section, while the $t$-channel contribution dominates at forward angles. The two scenarios yield very similar cross sections, whereas several SDMEs show appreciable differences. This indicates that polarization observables are sensitive to the spin structure and can provide key information for distinguishing between the two spin-parity assignments and for further constraining the quantum numbers of the intermediate baryon resonances. However, the limited precision of the available data for $K^{-}p \to \bar{K}_{2}^{*0}(1430)n$ restricts our ability to determine the properties of the intermediate resonances and the associated physical quantities. Therefore, more precise measurements of this reaction would be highly desirable.

</details>

## Quantum information and computing

### [Additive Combinatorics and Quantum Information Theory](https://arxiv.org/abs/2612.18993)
*Jop Bri\"et, Davi Castro-Silva, Arkopal Dutt et al.* · `quant-ph` · arXiv:2612.18993v1 · relevance 0.29

- **In one sentence**: A survey of the two-way links between quantum information theory and additive combinatorics, covering structural theorems and higher-order Fourier analysis as applied to quantum testing and learning, average-case complexity, de-quantization, and structure-versus-randomness decompositions.
- **In plain words**: This is a review article about how two areas of mathematics, one studying quantum computers and quantum information and the other studying patterns in sets of numbers, have started to borrow tools from each other. The authors describe how ideas from the second area have helped with tasks such as testing and learning quantum systems, and how they have produced new algorithms and mathematical insights. The text given is only the abstract, so it does not spell out specific results.
- **Why it matters**: Its value lies in gathering a set of connections that are spread across two fields into one overview, which may help researchers in either area find shared tools. The abstract does not give concrete outcomes, so the practical impact is unclear from this text alone.
- **Background needed**: - Quantum information theory: the study of computing and communicating with quantum systems, whose states can be in superpositions.
- Additive combinatorics: a field studying how sets of numbers or group elements can have additive structure, such as arithmetic progressions.
- Fourier analysis: breaking a function into simple waves or frequency components; "higher-order" versions extend this to more complex patterns.
- Structure-versus-randomness: the idea that any object splits into a structured part that can be described compactly and a random-looking part.
- Testing and learning: deciding whether an unknown object has a property, or working out its description from sample access.
- De-quantization: showing that a task thought to need a quantum computer can be done by a classical algorithm.
- Average-case complexity: how hard a problem is for typical inputs rather than worst-case ones. · level: research-level

<details><summary>Original abstract</summary>

In recent years, deep connections have emerged between quantum information theory and additive combinatorics, yielding new algorithms and mathematical insights in both fields. We survey these bidirectional connections, highlighting the interplay of structural theorems and higher-order Fourier analysis with quantum testing and learning, average-case complexity, de-quantization, and structure-versus-randomness decompositions.

</details>

### [PanDEMonium: Parallel Perturbed Detector Error Models for Fast and Accurate Decoding in Quantum Error Correction](https://arxiv.org/abs/2612.17800)
*Nicholas S. DiBrita, Ben Lindenbaum, Jason Ludmir et al.* · `quant-ph` · arXiv:2612.17800v1 · relevance 0.19

- **In one sentence**: PanDEMonium runs K perturbed, seeded copies of any belief-propagation-family decoder in parallel on the detector error model and returns the first correction that matches the syndrome, reducing iterations for BP, Relay-BP, BP+OSD and GARI across bivariate-bicycle, surface and color codes.
- **In plain words**: Quantum computers need a classical computer to figure out which errors happened, and that answer has to arrive faster than errors pile up. This paper proposes PanDEMonium, which takes a fast but sometimes stuck decoding method and runs several slightly randomized copies at once, keeping whichever copy gives a valid answer first. The authors report fewer iterations and similar or lower error rates across several code families, including tests on syndromes measured on IQM and Quantinuum hardware.
- **Why it matters**: Decoding speed is one of the practical limits on running error-corrected quantum computers, so a method that makes existing decoders run in parallel without changing them could matter. The text reports results in simulation and on hardware-measured syndromes, but it does not show how it performs at scales or with hardware noise beyond what was tested.
- **Background needed**: - Quantum error correction: spreading one logical bit of information over many fragile physical qubits and detecting errors through parity checks, called syndromes.
- Syndrome: the pattern of failed checks that a decoder uses to infer which errors occurred.
- Decoder: a classical algorithm that turns a syndrome into a proposed correction.
- Belief propagation (BP): an iterative message-passing algorithm on a graph; fast, but can oscillate or fail to converge on some codes.
- Detector error model (DEM): a probabilistic description of which hardware faults trigger which checks; its probabilities are the "priors" that get perturbed here.
- Iterations and logical error rate (LER): iterations measure decoding work; LER is the fraction of rounds where the encoded information is still corrupted after correction.
- Relay-BP, BP+OSD, GARI: other decoders in this family that improve accuracy but add serial steps. · level: research-level

<details><summary>Original abstract</summary>

Quantum error correction needs a classical decoder that keeps pace with the hardware, so that errors do not accumulate while qubits wait for corrections. Belief propagation (BP) decoders are fast, but on many codes they converge slowly or get trapped in cycles, and their accurate variants, Relay-BP and BP+OSD, fix this with serial work that lengthens decoding. This work presents PanDEMonium, which makes any BP-family decoder embarrassingly parallel: it runs K unmodified copies of the decoder, each initialized with its own seeded perturbation of the detector error model (DEM) priors, and returns the first correction that satisfies the syndrome. Across bivariate-bicycle, surface, and color codes, PanDEMonium reduces BP's mean iterations by 65% and its logical error rate from 7% to 3% per round, and it reduces the iterations of Relay-BP and BP+OSD by 47-65% and 64% at an equal or lower logical error rate (LER). It also speeds up GARI, which already races decoders in parallel, by 16% at a similar LER. These gains hold under iteration limits, at reduced precision, and on syndromes measured on IQM and Quantinuum quantum computers. PanDEMonium's code and data are available at https://github.com/positivetechnologylab/PanDEMonium.

</details>

## Optics and atomic physics

### [Laser Background Suppression in High-NA Resonant Dark-Field Microscopy through Controlled Pupil Underfilling](https://arxiv.org/abs/2612.18968)
*Fabian Maier, Martin Kernbach, Andreas W. Schell* · `physics.optics` · arXiv:2612.18968v1 · relevance 0.12

- **In one sentence**: A vectorial model of a high-numerical-aperture crossed-polarization dark-field microscope traces how excitation laser light leaks into the detection channel, and shows that deliberately underfilling the objective pupil with a decollimated beam suppresses this leakage before fiber filtering, with gold nanorods on glass as the test sample.
- **In plain words**: Scientists who study single tiny light emitters often need to shine a laser on them and then pick out their much weaker glow at the same colour, without the laser swamping the signal. This paper looks at a common setup that blocks the laser using polarization (the orientation of light's wave), and finds that at very wide light-collection angles some laser light gets twisted into the orientation that is supposed to be blocked. The authors modelled this leakage, traced it to light arriving at the steepest angles through the outer edge of the lens, and reduced it by slightly spreading out the laser beam so that less of the lens is used. In their gold-nanorod test, the reported peak-to-background ratio rose by roughly a factor of ten with multimode-fiber detection in their alignment.
- **Why it matters**: Cleaner laser rejection matters for resonant spectroscopy of quantum emitters, where the signal and laser share a wavelength and background limits what can be measured. The text supports the modelling and the roughly tenfold gain only for this particular alignment and a gold-nanorod sample, so its wider reach beyond this setup is not established here.
- **Background needed**: - Resonant excitation: the laser is tuned to the same wavelength the emitter emits at, so the laser must be filtered out.
- Crossed polarization: excitation and detection use perpendicular light orientations, so unscattered laser light is blocked by a polarizer.
- Numerical aperture (NA): a measure of how steeply light enters or leaves a lens; higher NA collects more light but makes polarization purity harder to maintain.
- Pupil underfilling: sending a beam that covers only part of the lens opening, which limits the steepest angles used.
- Decollimation: slightly diverging or converging a laser beam rather than keeping it parallel.
- Peak-to-background ratio: the signal peak height divided by the background level; higher means cleaner measurement.
- Multimode fiber: an optical fiber that carries many light paths, used here as a spatial filter before the detector. · level: research-level

<details><summary>Original abstract</summary>

Resonant spectroscopy of solid-state quantum emitters typically requires rejection of laser light at the same wavelength as the desired optical signal. Polarization-based confocal dark-field microscopy addresses this problem by employing crossed polarizations for excitation and detection. At high numerical aperture, however, part of the excitation laser light is converted into the nominally dark detection polarization and therefore limits laser rejection. Here we develop an end-to-end vectorial model that tracks the excitation laser through the complete high-NA resonant dark-field microscope. The model reproduces the background and identifies high-angle plane-wave components from the outer objective pupil as its dominant source. Guided by the model, we introduce geometric laser suppression by controlled decollimation of the excitation beam. In the optimal operating regime, the objective pupil is underfilled, reducing the effective excitation numerical aperture and suppressing the generation of cross-polarized background before fiber filtering. Experiments with gold nanorods on glass support the predicted operating regime and show an approximately one-order-of-magnitude increase in the fitted peak-to-background ratio with multimode-fiber detection in the present alignment. These results provide a practical route to more robust resonant dark-field operation and a quantitative framework for optimizing high-NA crossed-polarization microscopes.

</details>

### [A promising highly charged ion clock based on an orbital crossing in plutonium](https://arxiv.org/abs/2612.18042)
*Anastasia Borschevsky, I. Agust\'in Aucar, Ephraim Eliav et al.* · `physics.atom-ph` · arXiv:2612.18042v1 · relevance 0.11

- **In one sentence**: A theoretical proposal for an optical clock based on a highly charged plutonium ion (Pu11+), using a level crossing between the 5f5/2 and 6p3/2 orbitals to predict a narrow clock line at 1012 nm and a logic line at 637 nm.
- **In plain words**: This paper proposes a new kind of very precise clock built from a plutonium atom that has had 11 electrons stripped away. The authors use advanced atomic calculations to predict two laser-accessible transitions, and they study possible sources of error. They also suggest how the clock transition could be found experimentally using extreme-ultraviolet light in an electron-beam ion trap.
- **Why it matters**: Optical clocks are among the most precise timekeepers, and the paper argues that this ion's simple structure and low sensitivity to outside disturbances could make it a strong candidate. The text also says it may be sensitive to possible changes in the fine-structure constant and to violations of local Lorentz invariance, which could help test physics beyond the Standard Model; these are predictions, not measured results.
- **Background needed**: - An optical clock counts oscillations of laser light tied to a sharp atomic energy transition, rather than microwaves.
- A highly charged ion is an atom stripped of many electrons, which changes its energy levels and makes some transitions less sensitive to disturbances.
- Orbital crossing: two electron energy levels (orbitals) approach the same energy, so a transition between them can be unusually low in energy.
- A logic transition is a second, auxiliary line used to read out or control the ion's state for the clock.
- The fine-structure constant sets the strength of electromagnetic interaction; testing whether it drifts over time is a probe of new physics.
- Local Lorentz invariance is the principle that physical laws look the same in all directions and velocities; violations would signal new physics.
- Extreme-ultraviolet spectroscopy measures light in a very short-wavelength range; an electron-beam ion trap is a device that holds highly charged ions with an electron beam.
- The text is a theory proposal; the predicted wavelengths are calculations and have not been experimentally confirmed in the text provided. · level: research-level

<details><summary>Original abstract</summary>

We propose a highly charged ion optical clock based on the $5f_{5/2}$-$6p_{3/2}$ orbital crossing in Pu$^{11+}$. Using state-of-the-art atomic theory, we predict a narrow clock transition at 1012 nm and a logic transition at 637 nm, and investigate various possible sources of systematic effects. We also propose a scheme for identifying the clock transition using extreme-ultraviolet spectroscopy in an electron-beam ion trap. Simple electronic structure, availability of long-lived spin-zero isotopes, and low sensitivity to external perturbations, combined with enhanced sensitivity to variations in the fine-structure constant and violations of local Lorentz invariance, make Pu$^{11+}$ a particularly promising candidate for a high-precision optical clock and for searches for physics beyond the Standard Model.

</details>

## Fluids and plasma

### [Application of the FLIPEC, free-boundary, 2D equilibrium code to the interpretation of tokamak discharges with plasma flows and anisotropy](https://arxiv.org/abs/2612.18700)
*Sergio Garc\'ia Herreros, Luis Ra\'ul S\'anchez Fern\'andez* · `physics.plasm-ph` · arXiv:2612.18700v1 · relevance 0.11

- **In one sentence**: Using the free-boundary equilibrium code FLIPEC, this work studies how toroidal plasma flows and pressure anisotropy alter MHD equilibria in KSTAR-type tokamak discharges, and reports progress toward a curvilinear Grad-Shafranov-Bernoulli formulation with anisotropic pressure.</one_liner>
<parameter name="plain">Tokamaks are donut-shaped machines that confine very hot plasma with magnetic fields, and their equilibrium shape is usually calculated assuming the plasma is not flowing and pressure is the same in all directions. This thesis-style study relaxes those assumptions: for the KSTAR tokamak, it finds that plasma spinning around the torus lowers the current and volume, pushes the plasma and its X-point outward, and that active current control can prevent the volume loss and vertical shift. It also reports theoretical and early implementation work toward including uneven (anisotropic) pressure.
- **Why it matters**: Equilibrium reconstructions are used to interpret experiments and plan control of fusion plasmas, so errors from ignoring flows or anisotropy could affect that interpretation. The text reports a simple toroidal force-balance model that predicts the outward shift from the sonic Mach number, but it does not give quantitative comparisons, so the practical size of these effects is not established from the text alone.
- **Background needed**: - Tokamak: a donut-shaped magnetic device for fusion; KSTAR is a Korean example.
- MHD equilibrium: the balance between plasma pressure and magnetic forces that sets the plasma shape.
- Free-boundary code: computes the shape with the plasma edge determined self-consistently, including the X-point (magnetic null that shapes the edge).
- Toroidal flow and Mach number: plasma rotation around the donut; the sonic Mach number is the flow speed relative to the sound speed.
- Pressure anisotropy: pressure differing along and across magnetic field lines, which heating methods such as neutral beam injection (NBI) or ion cyclotron resonance heating (ICRH) can produce.
- Grad-Shafranov equation: the standard equation for axisymmetric equilibria; the Bernoulli form adds flow effects. · level: research-level

<details><summary>Original abstract</summary>

The calculation of MHD equilibrium configurations for tokamak plasmas is routinely performed for these fusion devices. Such calculations are usually performed under the assumption of negligible plasma flows and isotropic pressure. Nevertheless, plasma flows have been reported in various tokamaks, originating from external (NBI heating, biasing, etc.) or internal sources (transport barriers, intrinsic rotation). On the other hand, equilibrium reconstructions have shown that pressure anisotropy can be present during heating processes using sources like NBI or ICRH. My research focuses on these two phenomena. First, making use of the free-boundary code, FLIPEC, I present a study of the impact of toroidal flows on the plasma equilibrium for the KSTAR tokamak. Toroidal flows cause a decrease in plasma current and volume, as well as an outward displacement of the plasma and the X-point. Active control of the plasma current prevents volume loss and the vertical displacement of the X-point. A simple model for the toroidal force balance has been devised and checked, predicting the outward displacement based on the toroidal sonic Mach number $M_t^{c_s}$. Different rotation profiles have been studied, especially to investigate the rotation reversal observed in KSTAR and other tokamaks. Then, work to expand FLIPEC's capabilities has been started. Theoretical progress has been made to reach a curvilinear form of the Grad-Shafranov-Bernoulli system of equations with anisotropic pressure. This new system has been adapted for FLIPEC and its implementation has commenced to allow for future anisotropy studies.

</details>

### [Generation of Vortex Beams with Multiple Topological Charge Modes](https://arxiv.org/abs/2612.18005)
*Xiaofei Li, Yuanyuan Liu, Ting Xiao et al.* · `physics.plasm-ph` · arXiv:2612.18005v1 · relevance 0.11

- **In one sentence**: A 3D particle-in-cell simulation study proposing a multi-ring plasma "light fan" target that converts a Gaussian laser beam into a vortex beam carrying multiple orbital angular momentum (topological charge) modes, and reporting reduced stimulated Raman scattering relative to a Gaussian beam.
- **In plain words**: When a strong laser hits a plasma (a hot gas of charged particles), the light can be reshaped and can also lose energy to instabilities that hurt laser-driven experiments. This paper proposes shaping a plasma target into concentric rings so that a normal laser beam comes back out as a "vortex" beam, a beam whose light twists like a corkscrew around its center and carries several twist levels at once. Computer simulations suggest that this twisted beam suppresses one such instability, stimulated Raman scattering, more than an ordinary beam at the same power does.
- **Why it matters**: Controlling the twist (orbital angular momentum) of intense light through target design is a new degree of freedom for managing laser-plasma instabilities, which matter for fusion and particle-acceleration work. The text is a simulation-only study, so the reported suppression is a model result that has not been checked against experiments.
- **Background needed**: - Laser-plasma interaction: intense light hitting ionized gas or solid-density plasma, where the light can be reflected, scattered, or absorbed.
- Vortex beam: a light beam with a helical phase, like a corkscrew; its twist level is the "topological charge" or orbital angular momentum (OAM) mode number.
- Gaussian beam: the standard smooth, bell-shaped laser beam with no twist.
- Stimulated Raman scattering (SRS): an instability in which the laser energy scatters off plasma waves and is lost, reducing the energy delivered to the target.
- Particle-in-cell (PIC) simulation: a computer method that tracks many charged particles and fields together to model plasma behavior. · level: research-level

<details><summary>Original abstract</summary>

Vortex beams with a spatial topological structure and multiple orbital angular momentum (OAM) modes have attracted considerable attention in laser-plasma interactions. Here, we propose a scheme that uses a multi-ring plasma light fan to generate vortex beams with multiple topological charge modes. Modulating the target thickness and partitioning it radially into rings controls the phase of the incident Gaussian beam across different radial regions. We used three-dimensional particle-in-cell simulations to examine the generation and propagation of the resulting beam. We find that the plasma light fan converts the incident Gaussian beam into a vortex beam containing multiple topological charge modes, with pronounced azimuthal modulation and a broad OAM spectrum. Increasing the number of rings introduces additional topological charge modes into the reflected light, enabling flexible control over the OAM mode composition. Under the same incident power, the vortex beam with a broad OAM spectrum markedly suppresses the stimulated Raman scattering signal relative to a Gaussian beam. This approach generates and controls high-intensity vortex beams with multiple topological charge modes directly through target design, and offers a route to suppressing laser-plasma instabilities using the OAM degree of freedom.

</details>

## Biological physics

### [From single junctions to networks: margination of rigid particles in blood flow in a low-cost biomimetic microvascular network-on-a-chip](https://arxiv.org/abs/2612.18283)
*Mehdi Abbasi, Marc Leonetti* · `cond-mat.soft` · arXiv:2612.18283v1 · relevance 0.05

- **In one sentence**: A low-cost, rounded-channel microfluidic network mimicking branching arterioles and merging venules is used, with YOLO-based particle tracking, to show that rigid-particle margination depends on network junctions and peaks near 20% hematocrit.
- **In plain words**: Blood cells in the body tend to drift toward the walls of tiny vessels, and this drifting affects how drug carriers and other particles travel. The authors built a small chip with branching and merging channels that loosely copy the body's microvessels, then watched rigid particles in flowing red-cell suspensions. They report that the drift builds up at each branching point, drops again where channels merge, and is strongest at a moderate red-cell concentration of about 20 percent.
- **Why it matters**: Most lab studies of this effect use single straight channels, so showing that network layout changes the result is relevant to designing particle drug carriers and reading cell transport in vivo. Its reach beyond this chip setup is not established by the text alone.
- **Background needed**: - Margination: the tendency of heavier or stiffer particles to move out toward vessel walls as red blood cells push them aside.
- Hematocrit: the fraction of blood volume made of red blood cells; 20 percent is a moderate level, normal human blood is roughly 40 to 45 percent.
- Cell-free layer: a thin region near the vessel wall with few red cells, where wall-drifting particles tend to sit.
- Arterioles and venules: small vessels that branch out (arterioles) and merge back together (venules) in the microcirculation.
- Microfluidics: chips with channels only tens to hundreds of micrometres wide, used to model blood vessels.
- YOLO: a deep learning object-detection model, here used to automatically locate and track particles in video.
- Margination index and Vc/Vw ratio: measures of how far particles sit toward the wall and how fast particles move at the centre versus near the wall. · level: research-level

<details><summary>Original abstract</summary>

Margination---the lateral migration of particles toward vessel walls---governs the transport of circulating cells and drug carriers in the microcirculation, yet most microfluidic studies remain limited to single straight channels with rectangular cross section that lack the geometry and the connected topology of real vascular networks. Here, we present a low-cost biomimetic microfluidic platform with rounded cross-sections that combines a diverging arteriolar network and a converging venular network with physiological junction spacing. We integrated tunable multispectral illumination with a YOLO-based deep learning model for automated particle tracking, enabling us to quantify rigid particle margination in red blood cell suspensions across reservoir hematocrits from 5 per cent to 40 per cent. We find that margination develops non-uniformly across the network: the margination index increases monotonically along successive arteriolar bifurcations but drops at each venular confluence, where streamline mixing resets the cell-free layer. Velocity analysis reveals that near-wall and centreline particle speeds respond differently to hematocrit depending on local branch geometry, with the velocity ratio Vc/Vw decreasing from 4 to 1.5 as hematocrit rises. Optimal margination occurs at an intermediate hematocrit of approximately 20 per cent, reflecting a competition between steric expulsion from the red blood cell core and viscous damping at high cell concentrations. These results demonstrate that network topology modulates margination in ways that single-channel models cannot capture, with implications for the design of particulate drug carriers and the interpretation of cell transport in vivo.

</details>

## Climate, atmosphere and Earth

### [FourKoopNet: Learning Reusable Representations of Weather Dynamics with Koopman Evolution](https://arxiv.org/abs/2612.17825)
*Liu Zai, Iraklis Klampanos* · `cs.LG` · arXiv:2612.17825v1 · relevance 0.12

- **In one sentence**: FourKoopNet extends the FourCastNet neural weather model with a Koopman-theory latent evolution layer so that it can forecast at any time within 48 hours and reuse its latent weather representation for longer leads and for climate-class information.
- **In plain words**: Most AI weather models are trained to predict the weather at one fixed time ahead, even though the atmosphere changes continuously. This paper describes a model that stores the local weather trend in a compact hidden representation and moves it forward smoothly, so it can predict any moment within the next 48 hours. The authors report that it beats simple interpolation between 6-hour forecasts for fast-changing variables, and that its hidden representation can be reused for longer forecasts and for adding climate-class information.
- **Why it matters**: Reusable internal representations of weather dynamics could reduce the need to retrain separate models for each lead time or task. The gains reported are modest, though: the advantage over FourCastNet at longer leads is described as small, and short-lead accuracy is slightly lower. The text does not say how these results compare with other current weather models.
- **Background needed**: - Numerical weather prediction and deep learning weather models: neural networks trained on past atmospheric data to forecast future states.
- FourCastNet: an existing neural weather forecasting model that this paper builds on.
- Koopman theory: the idea that a nonlinear system can be described as evolving linearly in a suitable set of features (observables) of its state, which makes it easier to step forward in time.
- Latent vector: a compact numerical summary the encoder produces from the weather data, which the decoder turns back into a forecast.
- Lead time: how far ahead in time a forecast predicts; subseasonal-to-seasonal means roughly 2 weeks to 2 months.
- Anomaly correlation coefficient (ACC): a score measuring how well forecasts match observed departures from average conditions; higher is better.
- Geopotential and wind: standard atmospheric variables; geopotential describes the height of pressure surfaces. · level: research-level

<details><summary>Original abstract</summary>

Deep learning weather models are usually trained to forecast at one fixed lead time, while the real atmosphere changes continuously. The learned weather trend also remains in their weights, with no mechanisms to encode it in latent space, making it hard to reuse both at other lead times and for other weather-related tasks. We present FourKoopNet, a model that can forecast any moment within the next $48\,\text{hours}$. We extend an existing model, FourCastNet, with a layer based on Koopman theory, according to which a nonlinear system evolves linearly in a space of suitable features of its state. For each area, the encoder stores the local weather trend in a latent vector, the Koopman evolution layer moves this latent forward in time, and the decoder turns it into forecasts. We train the model on weather data $6\,\text{hours}$ apart, and test it at the hours in between. We then retrain only the decoder to forecast up to $44$ days ahead, and separately add knowledge of climate classes to the latent. At the hours in between, FourKoopNet loses less skill than linear interpolation for quickly changing variables, such as geopotential and wind. For unrolling into subseasonal-to-seasonal leads, it has a small advantage over FourCastNet from day $2$--$5$ to day $15$. For the other task, knowledge of climate classes can be transferred to the latent, with a change in anomaly correlation coefficient (ACC) of at most $0.001$. In exchange, at short leads its ACC is $0.3\%$ to $2.1\%$ lower than that of FourCastNet. These results suggest that a latent that holds the weather trend can be reused both at other lead times and for other tasks.

</details>

### [A Machine Learning Post-processor to Mitigate Displacement Errors in Ensemble Quantitative Precipitation Forecasts](https://arxiv.org/abs/2612.17418)
*Tyreek Frazier, Aniruddha Pathak, William A Gallus Jr et al.* · `physics.comp-ph` · arXiv:2612.17418v1 · relevance 0.11

- **In one sentence**: A machine-learning post-processor trained on MODE precipitation-object attributes and near-storm environment parameters is used to correct spatial displacement errors in HREF ensemble QPF for warm-season convective events.
- **In plain words**: Forecasts of heavy rain often get the storm's location wrong, even when they predict the amount of rain roughly right, and wrong placement matters a lot for flood warnings. This study trains a machine-learning tool on past forecast errors and local weather conditions to nudge predicted rain areas toward where they were likely to actually fall. The authors report that the adjusted forecasts were closer in location than the original ensemble, though their overall accuracy scores were similar to the originals.
- **Why it matters**: Location errors are a known weakness of rainfall forecasts, and better placement could help flash-flood prediction. The text reports a 46 km average centroid improvement over the ensemble and 19 km over the best single member, but it is a single study of one forecast system and one experiment period, so its general value is not yet established.
- **Background needed**: - QPF (quantitative precipitation forecast): a numerical prediction of how much rain will fall.
- Ensemble: a set of forecast runs with slightly different starting conditions or models, used to gauge uncertainty.
- HREF (High-Resolution Ensemble Forecast): an ensemble of high-resolution convection-allowing models that resolve thunderstorms directly.
- MODE (Method for Object-based Diagnostic Evaluation): a tool that treats rain areas as objects and measures their size, intensity, and position errors.
- Displacement error: how far a predicted rain area's centre is from the observed one.
- Post-processing: adjusting raw model output using statistics or machine learning, learned from past forecasts.
- Probability-matched mean and probability of exceedance: ways of summarising an ensemble into one rainfall map or a map of chances of exceeding a threshold.
- CSI (critical success index): a score combining hits, misses and false alarms for rain events.
- Reliability: whether stated probabilities match how often the event actually occurs. · level: research-level

<details><summary>Original abstract</summary>

Ensembles comprised of convection-allowing models have been shown to improve forecasts of heavy rain with warm-season convection. Although these ensembles improve the skill of quantitative precipitation forecasts (QPF), spatial displacement errors of precipitation remain problematic, especially in critical scenarios such as flood prediction. The present research aims to reduce spatial displacement errors in QPF through machine learning tools that use precipitation object attributes and near-storm environment parameters to predict precipitation centroid locations. Using the Method for Object-based Diagnostic Evaluation (MODE), precipitation object errors in High-Resolution Ensemble Forecast (HREF) members were characterized for 382 mesoscale convective events occurring in the warm seasons from 2018-2023. The MODE data and near-storm environment parameters were used to create a machine learning (ML)-based post-processor to correct displacement errors within the HREF ensemble. The ML-based post-processor was run in a pseudo-operational mode in real-time as part of the 2024 Flash Flood and Intense Rainfall (FFaIR) experiment. Probability-matched mean and probability of exceedance forecasts were generated and evaluated subjectively and objectively. The average precipitation centroid displacement error for the post-processed QPF ensemble improved by 46 km relative to the average displacement error of the original ensemble. When compared to the best HREF member, the NSSL 12z, the ensemble average improved by 19 km. The post-processed QPFs showed improved reliability compared to the HREF at several intensity thresholds. The critical success index of the probability-matched mean forecasts created for FFaIR showed similar performance between those derived from the original HREF QPF and those derived from the post-processed QPF.

</details>

## Cosmology

### [Dark Matter Production during Pauli-Blocked Seesaw Cosmology](https://arxiv.org/abs/2612.17544)
*Catarina Cosme* · `hep-ph` · arXiv:2612.17544v1 · relevance 0.13

- **In one sentence**: A study of how a heavy real-scalar Higgs-portal dark matter candidate can be produced during Pauli-blocked seesaw reheating, where a scalar population heats the Standard Model via right-handed neutrinos, with freeze-in and freeze-out branches and direct-detection predictions compared to LZ 2025 and projected XLZD sensitivity.
- **In plain words**: This paper asks how a hypothetical heavy form of dark matter could have been made in the very early universe, while the hot soup of particles was being reheated after inflation. The authors model a scalar particle population that passes its energy to ordinary matter through heavy neutral particles, and they include the quantum rule that limits crowded final states (Pauli blocking). They report which coupling strengths reproduce the observed dark matter amount, and how those choices relate to what underground detectors could eventually see.
- **Why it matters**: It links the unknown details of the early universe's reheating to a concrete, testable prediction for direct-detection experiments such as LZ and the planned XLZD. Whether the high-coupling branch is actually probed depends on the detector reaching the stated sensitivity, which the text does not establish beyond projection.
- **Background needed**: - Dark matter: unseen matter that makes up most of the matter in the universe; its abundance is measured and must be reproduced by any candidate.
- Freeze-in and freeze-out: two ways a relic population is set. Freeze-out: particles are abundant, then annihilate until their numbers stop changing. Freeze-in: particles are rare and are slowly produced until production stops.
- Reheating: the period after inflation when the universe's energy is transferred into hot ordinary particles.
- Seesaw and right-handed neutrinos: a mechanism giving tiny neutrino masses by introducing very heavy neutral partners that can decay into ordinary particles.
- Higgs portal: a hypothetical link where dark matter couples to the Standard Model through the Higgs boson.
- Pauli blocking: quantum rule that a process is suppressed when the final states are already occupied.
- Direct detection (LZ, XLZD): underground experiments looking for dark matter hitting atomic nuclei; the spin-independent cross section (sigma_SI) measures how likely such a hit is.
- Kinetic equations: equations tracking how particle populations change over time. · level: research-level

<details><summary>Original abstract</summary>

We investigate heavy real-scalar Higgs-portal dark matter production during Pauli-blocked seesaw reheating, in which a scalar population transfers energy to the Standard Model through right-handed neutrinos (RHNs). Using a reheating background obtained from momentum-dependent kinetic equations including Pauli blocking, we consider thermal Higgs scatterings, collisions between energetic Higgs particles from RHN decays and thermal Higgs particles (primary hard-thermal production), and dark matter pair annihilations. The energetic Higgs population is modeled by a phenomenological continuous-energy-loss prescription. For $m_s=5\,\mathrm{TeV}$ and $T_{\max}\simeq526\,\mathrm{GeV}$, the observed relic abundance admits low- and high-coupling solutions, corresponding to freeze-in and freeze-out during reheating within our reduced kinetic description. Primary hard-thermal production shifts the required couplings and extends the viable mass range, with solutions up to $m_s=10\,\mathrm{TeV}$ for $\kappa=10^{-3}$, the largest mass investigated. The high-coupling branch is potentially testable: LZ 2025 already excludes part of the lower-mass region, while the $5\,\mathrm{TeV}$ benchmark predicts $\sigma_{\rm SI}\simeq2.59\times10^{-47}\,\mathrm{cm}^2$, below the LZ 2025 limit but within the projected XLZD sensitivity for 1000 tonne-years. The low-coupling branch remains beyond XLZD reach throughout the investigated mass range.

</details>

### [It's only a paper MOND: Flat megaparsec-scale rotation curves as an artifact of photometric isolation](https://arxiv.org/abs/2612.18036)
*Qinxun Li, Kyle Dawson, Martin Kilbinger et al.* · `astro-ph.CO` · arXiv:2612.18036v1 · relevance 0.12

- **In one sentence**: Using spectroscopically confirmed isolated galaxies, the paper argues that the flat Mpc-scale rotation curves reported from a weak-lensing study are an artifact of galaxy isolation being selected with photometric rather than spectroscopic redshifts, and that the data favor declining curves consistent with NFW dark matter halos over the MOND prediction.
- **In plain words**: Galaxies spin, and the speed of stars and gas at their outer edges is usually read as evidence for unseen dark matter. A rival idea, MOND, predicts these speeds stay flat out to very large distances, and a recent study reported such flatness on megaparsec scales. This paper re-examines that claim using galaxies whose distances are measured precisely, and finds that isolated galaxies' curves actually decline, while the flat result appears to come from sloppy isolation selection.
- **Why it matters**: The result bears on whether a recent weak-lensing signal supports or challenges dark matter, a question with broad consequences in cosmology. The authors show that a plausible selection error can mimic the claimed signal, which is useful for anyone designing such measurements; whether the conclusions hold depends on the sample details, which the summary text does not give.
- **Background needed**: - Rotation curve: how orbital speed of matter in a galaxy changes with distance from its center; flat curves at large radius are usually taken as a sign of dark matter.
- Dark matter halo: an invisible mass distribution surrounding a galaxy; NFW is a standard profile whose speed declines at large radius.
- MOND (Modified Newtonian Dynamics): an alternative to dark matter that changes gravity at very low accelerations and predicts flat curves.
- Weak lensing: measuring slight distortions of background galaxy images caused by mass in foreground structures.
- Spectroscopic vs photometric redshift: spectroscopic redshifts come from precise light spectra and are accurate; photometric redshifts are estimated from broad color filters and are much less precise, so galaxies can be wrongly judged isolated.
- Two-halo term and satellite contamination: nearby galaxies' mass or companion galaxies can contaminate signals at large radii.
- Sigma (σ): a measure of statistical significance; higher means less likely to be chance. · level: research-level

<details><summary>Original abstract</summary>

Flat rotation curves of galaxies at kpc scale have been interpreted as evidence for dark matter. An alternative phenomenology, Modified Newtonian Dynamics (MOND), predicts that the flatness extends to the Mpc scale, whose observational detection is claimed by a recent weak-lensing measurement, as a challenge to dark matter. Selecting isolated galaxies with spectroscopic redshifts, we find clear evidence that their rotation curves decline at $2.6\sigma$. The declining rotation curves are consistent with Navarro--Frenk--White halos and reject the flat model predicted by MOND at $6$--$7\sigma$. In dense environments, the two-halo contribution or the satellite contamination is responsible for flat or rising curves at large radii. The root reason for the MOND-like flat rotation curves is a failure to select isolated galaxies from photometric redshifts. We demonstrate this by injecting redshift errors into the spectroscopic sample.

</details>

## Galaxies

### [SCARF: Simulating clustered star formation in the early galaxies](https://arxiv.org/abs/2612.18904)
*Yingtian Chen, Oleg Y. Gnedin, Hui Li et al.* · `astro-ph.GA` · arXiv:2612.18904v1 · relevance 0.18

- **In one sentence**: SCARF is a suite of ten cosmological zoom-in hydrodynamical simulations with a sub-grid star cluster formation model, examining how cluster-dominated star formation in z≳5 lensed galaxies arises from gas-rich early environments.
- **In plain words**: Telescopes such as JWST have seen very distant, young galaxies whose star formation is concentrated in compact, cluster-like blobs. This paper builds computer simulations of ten early galaxies, tracking how their star clusters form along with the galaxies, and compares the results with observations. The authors report that the galaxies match the usual trend of star formation rate versus stellar mass, but their short-term star formation is very bursty, and cluster formation efficiency rises with star formation intensity and levels off near 50%.
- **Why it matters**: It offers a possible physical explanation for why JWST sees clusters dominating star formation in early galaxies: the authors argue it is a natural result of gas-rich conditions rather than an unusual mode. Whether this holds up depends on the sub-grid cluster model and simulation assumptions, which the summary does not detail.
- **Background needed**: - Redshift z: a measure of distance and look-back time; z≳5 means the light comes from when the universe was under about a billion years old.
- Stellar mass and star formation rate (SFR): how much mass is in stars and how fast new stars are being made.
- Star-forming main sequence: the tight, roughly linear relation between a galaxy's stellar mass and its SFR.
- Gravitational lensing: a foreground mass bends light from a background galaxy, magnifying it so fine detail is visible.
- Zoom-in simulation: a cosmological simulation that focuses resolution on one galaxy and its surroundings.
- Sub-grid model: a simplified recipe for processes too small for the simulation grid to resolve, such as individual star cluster formation.
- Initial cluster mass function: the distribution of cluster masses at birth; a slope of about -2 means many small clusters and few large ones.
- Cluster formation efficiency: the fraction of newly formed stars that end up in bound star clusters.
- Dex: a logarithmic unit; 0.2 dex scatter is about a 60% spread and 1 dex is a factor of ten. · level: research-level

<details><summary>Original abstract</summary>

James Webb Space Telescope (JWST) observations of lensed galaxies at $z\gtrsim5$ have revealed compact, star cluster-like systems that host majority of the total star formation. Understanding their origin requires simulations that connect cluster growth to the quickly evolving galactic environment. In this work, we present the Simulating Clustered stAR Formation (SCARF) project, a suite of cosmological zoom-in hydrodynamical simulations with a detailed sub-grid model for star cluster formation. The ten simulated galaxies reach stellar masses of $10^{9-10}\,M_\odot$ by $z=5$, typical of JWST galaxies at this epoch, covering morphologies from thin disks to giant clumps. Their star formation rates (SFRs) measured on a timescale of 100-Myr reproduce the nearly linear star-forming main sequence. However, the SFR measured over 10-Myr is highly bursty: the scatter rises from about 0.2 dex at $M_\star=10^{10}\,M_\odot$ to about 1 dex at $M_\star=10^8\,M_\odot$. This burstiness reflects the rapid formation of massive clusters (age spread $\lesssim1$ Myr) and their strong feedback on the host galaxy interstellar medium. The resulting initial cluster mass function has a slope of $-2.13\pm0.07$, similar to young clusters in the local Universe and the high-$z$ massive clusters. We find that the cluster formation efficiency rises with the SFR surface density and saturates at around $50\%$, matching observations of both nearby and high-$z$ galaxies. These results suggest that the cluster-dominated star formation seen by JWST is a natural outcome of gas-rich environments in the early galaxies, not an exotic mode.

</details>

### [The Milky Way Rotation Curve from Non-Dirichlet General Relativity](https://arxiv.org/abs/2612.13955)
*K. Sravan Kumar, Wolfgang J. R. Enzi, David J. Bacon* · `astro-ph.GA` · arXiv:2612.13955v1 · relevance 0.15

- **In one sentence**: The paper applies a non-Dirichlet formulation of general relativity, with a statistically coarse-grained gravitational source on finite timelike hypersurfaces, to fit the Milky Way's rotation curve against 54 Gaia/APOGEE and inner-Galaxy HI/CO measurements and compares it with Einasto dark-matter-halo models in standard GR.</one_liner>
<parameter name="plain">The paper asks whether the way the Milky Way's stars and gas orbit its centre can be explained by a modified geometric version of Einstein's gravity, without invoking dark matter. The authors fit their model to 54 measured orbital speeds and compare it with the standard approach, which adds an invisible dark-matter halo. They report that the new model fits about as well as the halo model alone, and fits better when a prior link between stellar mass and halo mass is included.
- **Why it matters**: Explaining galactic rotation without dark matter is a long-running question in cosmology, so a test on the best-measured galaxy is of interest. The text reports only one galaxy and a Bayesian model comparison, so it is too early to say whether this formalism is correct; a companion paper tests 143 other galaxies from the SPARC database.
- **Background needed**: - Rotation curve: how fast stars and gas orbit at each distance from a galaxy's centre; flat curves at large radius are the usual sign of dark matter.
- Dark matter halo: an invisible mass distribution assumed in standard models; the Einasto profile is one common shape for it.
- General relativity (GR): Einstein's theory of gravity; the Einstein-Hilbert action is its standard mathematical starting point.
- Dirichlet vs non-Dirichlet: a technical choice about which boundary conditions are fixed when the theory is applied to a finite region of spacetime.
- Bayesian evidence and Bayes factor: a score for how well a model explains data, averaged over its parameters; a log Bayes factor of about 8 is a strong preference.
- Stellar-to-halo mass relation (SHMR) prior: an externally derived expectation linking a galaxy's stellar mass to its halo mass.
- Gaussian-process covariance: a way of accounting for measurements at nearby radii being correlated.
- Gaia, APOGEE, HI/CO: survey and observation datasets for stellar motions and interstellar gas. · level: research-level

<details><summary>Original abstract</summary>

We investigate the Milky Way galactic rotation curve within a non-Dirichlet formulation of general relativity (ND-GR) based on the Einstein-Hilbert (EH) action for finite timelike hypersurfaces. We retain the canonical momentum associated with the induced hypersurface geometry and use statistical area-to-volume coarse-graining to construct an effective gravitational source. We solve the resulting stationary spherical weak-field equation for the observed baryonic distribution. We confront the predicted circular velocities with 54 measurements from Gaia/APOGEE stellar kinematics and inner-Galaxy HI/CO observations of the Milky Way (MW) galaxy, accounting for radial correlations through a Gaussian-process covariance. We compare the ND-GR prediction with those from standard (Dirichlet) GR assuming an Einasto dark matter halo with and without stellar-to-halo mass relation (SHMR) priors. We found that ND-GR and the Einasto profile free from SHMR constraints have nearly equal Bayesian evidence. When we impose the SHMR prior, ND-GR is preferred by a logarithmic Bayes factor of approximately $8.2$. Furthermore, finite-radius matching of the ND-GR solution gives a Keplerian exterior consistent with recent Gaia-based reconstructions of the MW rotation curve. The inferred matching radius and effective Galactic mass are $17.42^{+0.37}_{-0.32}\,{\rm kpc}$ and $1.957^{+0.039}_{-0.025}\times10^{11}M_\odot$, respectively. Thus, our analysis provides a geometrical explanation of the MW galactic rotational curve from non-Dirichlet GR without dark matter or modification of the EH action. In a companion paper, we further test the formalism with the 143 galaxies from the Spitzer Photometry and Accurate Rotation Curves (SPARC) data.

</details>

## Exoplanets and planetary science

### [A Prograde and Aligned Orbit for the Disintegrating sub-Martian Exoplanet BD+05 4868 Ab](https://arxiv.org/abs/2612.17747)
*Steven Giacalone, Andrew W. Howard, Morgan Saidel et al.* · `astro-ph.EP` · arXiv:2612.17747v1 · relevance 0.10

- **In one sentence**: Using Keck Planet Finder radial velocities and CHEOPS photometry across three transits, the authors measure a projected spin-orbit tilt of 14° (+22/−23) for the disintegrating sub-Martian planet BD+05 4868 Ab, consistent with alignment and excluding polar and retrograde orbits.
- **In plain words**: Some very small rocky planets orbit so close to their stars that they are steadily crumbling, leaving dust tails that dim the star. This paper measures how tilted the orbit of one such planet, BD+05 4868 Ab, is relative to its star's equator. The result is consistent with the orbit lining up with the star's spin, which suggests the planet may have settled into its close orbit calmly rather than being thrown inward.
- **Why it matters**: Orbital tilt is one of the few clues to whether a planet formed quietly in place or was flung inward by gravitational interactions with other planets, and this is the first such measurement for a disintegrating planet. The uncertainty is large (about ±22°), so the finding is a modest constraint rather than a settled answer, and it is one case among only four known disintegrating planets.
- **Background needed**: - Exoplanet: a planet orbiting a star other than the Sun.
- Disintegrating planet: a rocky world so close to its star that it loses material as dust, shedding comet-like tails that block part of the starlight during transit.
- Transit: the dip in starlight when a planet passes in front of its star; the dip's shape and timing carry information about the orbit.
- Radial velocity: measuring the star's small back-and-forth wobble from its planet's pull, which gives the planet's mass.
- Projected orbital tilt (spin-orbit angle): how far the planet's orbit is tilted relative to the star's equator, seen in projection on the sky. Aligned (near 0°) suggests a calm origin; polar or retrograde suggests a more violent one.
- Keck Planet Finder and CHEOPS: a ground-based spectrograph and a space telescope used for the observations.
- Sub-Martian: less massive than Mars. · level: research-level

<details><summary>Original abstract</summary>

The smallest detectable exoplanets are disintegrating planets: rocky worlds less massive than Mars orbiting so close to their stars that they shed comet-like tails of dust that obscure large fractions of the stellar surface. However, these worlds are short-lived, with mass-loss rates that are predicted to destroy them within a few million years, making them rare relative to intact planets. Only four disintegrating planets have been discovered thus far and their origin is still largely shrouded in mystery. Do these planets form quiescently like other close-in, rocky exoplanets? Or do they have more dynamically turbulent origin, beginning their lives at greater distances only to be launched inward via interactions with other planets? The tilt angle between the planet orbit and the stellar equator can discriminate between these possibilities, but this angle has never been measured for a disintegrating planet. Here, we report contemporaneous Keck Planet Finder radial velocities and CHEOPS photometry of three transits of the disintegrating planet BD+05 4868 Ab, from which we measure a projected orbital tilt of $\lambda = 14 ^\circ$ $^{+22}_{-23}$. Our measurement is consistent with alignment and excludes polar and retrograde orbits, favoring a relatively quiescent origin. BD+05 4868 Ab is the lowest-mass exoplanet with a measurement of orbital tilt to date.

</details>

### [No recent long-lived habitable states on Venus due to spin-climate interaction](https://arxiv.org/abs/2612.18527)
*Andrea M. Salazar, Robin Wordsworth* · `astro-ph.EP` · arXiv:2612.18527v1 · relevance 0.10

- **In one sentence**: A coupled atmospheric-tide and spin-evolution model argues that a habitable Venus would have spun up into a fast-rotating, weakly cloudy state that triggers a runaway greenhouse, limiting any habitable period to early and short-lived episodes.
- **In plain words**: This paper asks whether Venus, the hot planet next door to Earth, could once have had liquid surface water. The authors model how a warm, habitable atmosphere would push on the planet's rotation through atmospheric tides, and how that change in spin would in turn change the clouds and climate. They find that such a feedback would drive Venus toward a fast spin with thin clouds, which heats the planet into a runaway greenhouse, so any habitable phase would have been early and brief.
- **Why it matters**: It ties Venus's present slow rotation and its history of possible habitability together, suggesting that the spin itself may be a record of climate past. It also has a stated implication for exoplanets: Venus-like worlds around Sun-like stars may rarely be seen in a habitable state. The text does not show how well the model matches observations, so these conclusions should be read as model results.
- **Background needed**: - Habitable here means the surface could hold liquid water, which depends on how much sunlight the planet receives and how much cloud reflects it.
- A runaway greenhouse is a feedback in which heating evaporates water, which traps more heat, until the oceans are lost.
- Atmospheric thermal tide: a daily pulse of atmospheric pressure and heating that exerts torque on the planet and can change its rotation speed.
- Venus rotates very slowly today (its day is longer than its year), which is unusual among the planets.
- The Sun was dimmer when the Solar System was young and has brightened over billions of years, so the rotation needed to keep Venus habitable changes with time.
- A giant impact is a large collision that could have altered a planet's spin during formation. · level: research-level

<details><summary>Original abstract</summary>

Venus could have been habitable with surface liquid water for up to four billion years if it always had a slow rotation that promoted strong cloud cover. However, atmospheric evolution can affect spin through the atmospheric thermal tide, and past habitable periods could therefore drive Venus into a spin state different from that observed today. This coupling between climate and rotation rate has not been considered in previous studies of Venus's habitability history. Here we show using a coupled atmospheric tide and spin evolution model that the strong atmospheric thermal tide generated by a habitable atmosphere pushes the planet into a rapidly rotating regime with weak cloud cover, inducing a runaway greenhouse. In the model, the duration of the habitable state decreases the later it begins, as a brighter Sun requires progressively slower rotation to maintain habitability. The maximum duration is 300 million years if Venus's initial rotation rate was slow and habitability started soon after formation. Only planets with initial rotation periods longer than 4 days reached a modern Venus spin state within the age of the Solar System, suggesting a giant impact slowed Venus's rotation during formation. Our results suggest that if Venus had a habitable state, it was early in its history and short-lived. They also imply that Venus-like exoplanets around Sun-like stars are unlikely to be observed in a habitable state.

</details>

## High-energy astrophysics

### [Two distinct mechanisms for radio pulsar emission: observational evidence from Murriyang and MeerKAT](https://arxiv.org/abs/2612.17835)
*Ma\l{}gorzata Cury\l{}o, Simon Johnston, Ashley Bransgrove et al.* · `astro-ph.HE` · arXiv:2612.17835v1 · relevance 0.14

- **In one sentence**: Using phase- and frequency-resolved polarimetry and spectra of 53 millisecond pulsars, the authors separate profile components from the polar cap and from beyond the light cylinder and compare their spectral indices, linear polarisation fractions, and luminosity correlations with the magnetic field strength at the light cylinder.
- **In plain words**: Pulsars are rapidly spinning dead stars that sweep beams of radio waves past Earth, and it is still unclear where in their magnetic environment those radio waves are made. This paper analyses radio measurements of 53 fast-spinning millisecond pulsars to split each pulse into parts that likely come from two different regions. The authors report that one part behaves like the general pulsar population, while the other part varies much more widely and tracks the magnetic field strength at the outer edge of the pulsar's magnetosphere.
- **Why it matters**: If the two parts really come from different emission mechanisms, this would support the idea that radio emission has more than one origin, a question open for decades. The text does not establish the physical mechanisms themselves; it argues for them by comparison with numerical simulations of pulsar magnetospheres, so the interpretation remains a proposal.
- **Background needed**: - Pulsar: a rapidly rotating neutron star that emits beams of radio waves, seen as regular pulses.
- Millisecond pulsar: a pulsar spinning hundreds of times per second, often old and recycled by accretion from a companion star.
- Polar cap: the region near the star's magnetic poles where field lines are anchored; one suspected source of radio waves.
- Light cylinder: the imaginary surface where co-rotation with the star would reach the speed of light; emission from beyond it near the current sheet is linked to gamma-ray production.
- Magnetosphere: the plasma-filled magnetic envelope surrounding the star.
- Spectral index: how brightness changes with radio frequency; polarisation fraction: how much of the wave's orientation is aligned.
- Polarimetry: measuring the orientation of radio wave oscillations; numerical simulations: computer models used to test emission theories. · level: research-level

<details><summary>Original abstract</summary>

After decades of studies, the mechanisms responsible for coherent radio emission from pulsars remain poorly understood. Recent observations and theoretical considerations suggest that there are at least two distinct regions producing radio waves: above the polar cap and beyond the light cylinder near the current sheet where gamma rays are produced. Here, we analyse phase- and frequency-resolved polarimetric and spectral data from a sample of 53 millisecond pulsars to identify separate profile components originating from the polar cap and from beyond the light cylinder. We show that spectral indices and linear polarisation fractions of the polar cap components resemble those of the general pulsar population, whereas for the light cylinder components both properties are characterised by much wider, possibly bimodal distributions. In particular, we find strong correlation of luminosity and spectral index of the light cylinder components with the magnetic field strength at the light cylinder, which is not observed for the polar cap components. We argue that these differences are indicative of two distinct emission mechanisms and discuss them in the context of numerical simulations of pulsar magnetospheres.

</details>

### [Equal- and unequal-mass subpopulations of binary black holes with distinct spins](https://arxiv.org/abs/2612.18144)
*Jack Heinzel, Matthew Mould* · `astro-ph.HE` · arXiv:2612.18144v1 · relevance 0.12

- **In one sentence**: The paper introduces an improved nonparametric PixelPop model and applies it to GWTC-5 gravitational-wave data to map the joint four-dimensional population of binary black-hole masses, mass ratios, and effective aligned and precessing spins.
- **In plain words**: The paper studies pairs of black holes that spiral together and merge, producing gravitational waves that detectors on Earth can pick up. The authors use a flexible statistical model, with no fixed shape assumed in advance, to build a detailed map of how masses and spins are distributed across the observed merger catalogue (GWTC-5). They report several peaks in the mass distribution, with different spin patterns depending on whether the two black holes have similar or quite different masses.
- **Why it matters**: Mass and spin patterns in the merger population are clues to how these black holes formed, such as whether some came from earlier mergers. The paper suggests that the heavier ~21 solar-mass sources may not fit a simple repeated-merger picture, though the text does not settle that question.
- **Background needed**: - Binary black hole: two black holes orbiting each other until they merge; the merger sends out gravitational waves, ripples in spacetime.
- Gravitational-wave catalogue (GWTC): a public list of detected mergers; this paper uses its fifth release.
- Population inference: estimating the overall distribution of source properties from many noisy detections, rather than studying one event.
- Nonparametric model: a model that lets the data shape the distribution instead of forcing a fixed formula; PixelPop divides the parameter space into pixels.
- Mass ratio q: the lighter black hole's mass divided by the heavier one's; q near 1 means similar masses.
- Spin: how fast a black hole rotates and in which direction. Effective aligned spin measures spin along the orbit; precessing spin measures spin tilted out of it.
- Solar mass (M☉): a unit of mass equal to the Sun's mass.
- Repeated mergers: a black hole formed by an earlier merger that then merges again, which tends to produce heavier black holes with particular spins. · level: research-level

<details><summary>Original abstract</summary>

The astrophysical processes leading to binary black-hole mergers imprint features in the underlying joint distribution of source properties that are measurable with gravitational waves, such as masses and spins. Uncovering these features requires flexible multidimensional population models. To this end, we introduce an improved version of the nonparametric model PixelPop and use GWTC-5 to infer the four-dimensional population of masses, mass ratios, and effective aligned and precessing spins in high resolution. Near equal masses, the mass spectrum peaks at $\sim 10\,M_\odot$ and $\sim 32\,M_\odot$, with narrow effective-spin distributions and preferential spin alignment at $\sim 10\,M_\odot$ but consistency with isotropic spins at $\sim 32\,M_\odot$. For mass ratios $q \sim 0.5$, we observe primary-mass features at $\sim 21\,M_\odot$ and $\sim 59\,M_\odot$ with wider spin distributions, broadly consistent with the products of repeated black-hole mergers. However, the $\sim 21\,M_\odot$ sources are in slight tension with this interpretation, as their primary black holes are typically heavier and their precessing spins typically smaller than expected from the merger remnants of $\sim 10\,M_\odot$ sources.

</details>

## Stars and the Sun

### [Intrinsic multiplicity of OB stars from Gaia DR4 epoch astrometry: binary fraction and period distributions across mass and age](https://arxiv.org/abs/2612.19019)
*Jasmine Vrancken, Hugues Sana* · `astro-ph.SR` · arXiv:2612.19019v1 · relevance 0.11

- **In one sentence**: Uses Gaia DR4 epoch astrometry and an SDSS-V catalogue of OB stars, with a simulation-based selection function, to measure the binary fraction and orbital period distribution of massive stars as functions of mass and age.
- **In plain words**: This paper asks how often very massive, hot stars (called OB stars) have a companion star orbiting them, and how far apart those pairs typically are. The authors used precise repeated position measurements from the Gaia space telescope's upcoming fourth data release, matched to mass and age estimates from a large survey catalogue. They report that roughly 22 to 25 percent of these stars have companions at separations of about 100 to 2000 days, after correcting for detection biases.
- **Why it matters**: Massive binaries drive models of how stars evolve in pairs and of stellar populations, but past samples were small for orbits longer than about 100 days. The reported period distribution, which needs an exponential cutoff beyond a single power law, and the weak hints of age dependence are the parts most worth checking against later work.
- **Background needed**: - OB stars: very hot, very massive young stars, typically several to tens of times the Sun's mass.
- Binary fraction: the share of stars that have a companion star.
- Orbital period distribution: how the orbit durations of binary pairs are spread out; often described by a power law (a formula where one quantity scales as a power of another).
- Gaia astrometry: the Gaia satellite measures star positions very precisely over time; a star wobbling because of an unseen companion reveals the orbit.
- Selection function: a map of which binaries the survey can detect, needed to correct counts for missed systems; here built from simulated binaries.
- Kuiper test: a statistical test for whether two samples come from the same distribution.
- Gaia DR4 and SDSS-V: an upcoming Gaia data release and a large spectroscopic survey, respectively. · level: research-level

<details><summary>Original abstract</summary>

Binary statistics of massive stars are crucial input for binary evolution theories and population synthesis models. Nevertheless, massive binaries has so far been constrained by small samples, in particular for periods longer than ~100 d. Gaia DR4 epoch astrometry now enables the analysis of a large, homogenous sample in this period range. We aim to constrain the binary fraction and orbital period distribution of OB stars as a function of primary mass and age, using a large homogenous sample characterized by SDSS-V and Gaia DR4. We fit astrometric orbital solutions to the Gaia DR4 epoch astrometry and combine them with masses and ages from an SDSS-V catalogue of OB stars. We derive our four-dimensional selection function by deploying our binary detection and orbital fitting approach on 10^6 simulated binaries covering the parameter space that we investigate. This allows us to constrain the intrinsic binary fraction and orbital parameter distribution as a function of the stellar masses, orbital periods and sample distances. We search for mass and age dependence of the period distributions with a Kuiper test. Within 100 and ~2 000 d, we obtain bias corrected binary fractions of 21.9--25.4% for primary masses between 2.8 and 47 Msun. Our sample contains ~5 500 characterized binaries, substantially extending the number of massive binaries at long periods and complementing spectroscopic samples at shorter periods. When combined with the short period constraints of previous studies, the period distribution is not well described by a single power law over $\log P \in [0.15, 3.5]$; an additional exponential cutoff is required. We find a hint of age dependence in the period distribution and binary fraction of our highest mass bin (15--47 Msun), however, no statistically significant dependence on age, neither at 2--6~Myr for the high mass stars nor up to ~400 Myr for the intermediate mass stars.

</details>

### [The synchronized solar dynamo](https://arxiv.org/abs/2612.18436)
*F. Stefani, G. M. Horstmann, G. Mamatsashvili et al.* · `astro-ph.SR` · arXiv:2612.18436v1 · relevance 0.10

- **In one sentence**: The paper proposes that tidal forcing of three magneto-Rossby waves in the solar tachocline, with periods of 100 to 300 days, produces beat periods matching the quasi-biennial, Schwabe, Hale, and Suess-de Vries solar cycles.
- **In plain words**: The Sun's magnetic activity rises and falls on several known timescales, from about two years up to roughly two centuries. This paper proposes a single model that tries to explain all of these rhythms at once, using a pull from the planets acting on waves deep inside the Sun. The authors report that a refined version of the model correlates strongly (up to 0.88) with extreme solar events, and they suggest it may also explain why the Sun is quieter than similar stars.
- **Why it matters**: Explaining the Sun's many cycles with one mechanism would be useful for forecasting solar activity, which affects satellites and power grids on Earth. The text gives only the abstract, though, so it does not show how robust the link to planetary motion is, and the claims about quietness relative to other stars are offered as a possibility rather than a demonstrated result.
- **Background needed**: - The solar dynamo is the process, thought to occur in the Sun's interior, that generates its magnetic field and drives the sunspot cycle.
- The tachocline is a thin layer at the base of the Sun's convection zone where the rotation rate shifts sharply.
- Magneto-Rossby waves are slow waves in a rotating, magnetized fluid, driven here by the tides raised on the Sun by the planets.
- A beat period is the slow repeating pattern that arises when two periodic signals of similar frequency interfere.
- Known solar rhythms: the quasi-biennial oscillation (about 1.7 to 2 years), the Schwabe sunspot cycle (about 11 years), the Hale magnetic cycle (about 22 years), and the Suess-de Vries cycle (about 193 years).
- Forecasting claims and correlations with extreme events depend on the model details, which the abstract does not describe. · level: research-level

<details><summary>Original abstract</summary>

We present a model of the solar dynamo which appears capable of consistently explaining its various periodicities across a wide range of timescales. This model is based on the tidal triggering of three magneto-Rossby waves in the solar tachocline with periods ranging from 100 to 300 days. The first beat period of these three waves corresponds to the quasi-biennial oscillation (QBO) of 1.723 years, while the second beat period of 11.07 years corresponds to the Schwabe cycle. A further beat between the 22.14-year Hale cycle and a 19.86-year period, related to the rosette-like motion of the Sun around the barycenter of the planetary system, leads to a Suess-de Vries cycle of 193 years. A refined version of the model shows a strong correlation of up to 0.88 with extreme solar events. The model may also explain why the Sun is much quieter than other stars of a similar type.

</details>

## Chemical physics

### [Machine-learned molecular dynamics on a photonic processor](https://arxiv.org/abs/2612.18783)
*Pascal Friederich* · `physics.comp-ph` · arXiv:2612.18783v1 · relevance 0.19

- **In one sentence**: The paper runs molecular dynamics with neural-network interatomic potentials evaluated on a commercial photonic (analog optical) processor and finds that its precision suffices for three test systems, with projected speed-ups depending on future hardware throughput.
- **In plain words**: Computer simulations of how atoms move use machine-learned rules for the forces between them, but each tiny time step needs a large neural-network calculation, which limits how long a simulation can run. This work tests whether a photonic chip, which does the core arithmetic with light and is faster and more energy-efficient, can run these simulations despite its analog errors. The authors report that for proton transfer in water, lithium movement in a solid electrolyte, and a ring-closing reaction, the photonic runs gave structures, dynamics and free energies that mostly matched the same networks run on a normal CPU within statistical noise.
- **Why it matters**: It shows that analog photonic hardware can keep errors small enough for long chained simulations, where each output feeds the next input, which is a harder test than single predictions. The estimated speed-ups are projections that depend on future hardware that evaluates the whole network, so they should be read as conditional rather than demonstrated.
- **Background needed**: - Molecular dynamics: simulating atom motion by repeatedly computing forces and taking small time steps (femtoseconds, quadrillionths of a second).
- Machine-learned interatomic potential: a neural network trained to mimic quantum-mechanical energies and forces at much lower cost.
- Foundation model: a large pretrained model; here its knowledge is distilled into a smaller network that the photonic chip can run.
- Photonic processor: hardware that performs matrix multiplications with light; it is analog, so results carry small errors.
- Chain rule: the calculus step used to get forces from energy; errors in products it amplifies are why some parts stay on the CPU.
- Committee of networks: several models run together to estimate uncertainty, which multiplies the cost.
- Free energy: a thermodynamic quantity describing which states a system prefers, computed from many simulated configurations. · level: research-level

<details><summary>Original abstract</summary>

Machine-learned interatomic potentials give near-quantum accuracy in molecular dynamics, but every femtosecond time step requires a full network evaluation, which limits the accessible timescales. Photonic processors promise fast and energy-efficient matrix products, yet it is unknown whether simulations, in which every output becomes the next input, tolerate their analog errors, and what speed-up can potentially be expected. Here we run molecular dynamics with neural-network potentials evaluated on one of the first commercially available photonic processors, for proton transfer in a water cluster, lithium diffusion in a solid electrolyte and a ring-closing reaction. Networks distilled from foundation models into the operations of the photonic processor reproduce the structure, dynamics and free energies of the same networks on a CPU, mostly within statistical noise. We show that the precision of current photonic hardware meets the error tolerance of molecular dynamics, for a global descriptor once the few products amplified by the chain rule stay on the CPU. The time per call of the photonic processor already meets the requirement for a speed-up, and we determine the throughput at which future photonic processors that evaluate the whole network would accelerate atomistic simulations, several-fold for single networks and by more than an order of magnitude for committees of networks.

</details>

### [The Signatures of Nuclear Motion in Electronic Excited State Dynamics of Water Complexes](https://arxiv.org/abs/2612.18610)
*Hannah Bertschi, George Trenins, Connor L. Box et al.* · `physics.chem-ph` · arXiv:2612.18610v1 · relevance 0.10

- **In one sentence**: Simulations using real-time TDDFT with multitrajectory Ehrenfest dynamics show that nuclear motion, including quantum and anharmonic effects, can reverse light-induced charge transfer in a phenanthrene/water dimer and that a hydrogen motion in one water molecule plays a decisive role.
- **In plain words**: This paper studies what happens when light hits a small complex of a carbon-based molecule (phenanthrene) stuck to a water molecule, causing an electron to shift from one part to another. The authors used computer simulations of how the atoms move, and found that the wobbling and jiggling of the atoms, including quantum effects, can flip the direction of that electron shift. They also found that one hydrogen atom's motion in a water molecule is especially important.
- **Why it matters**: Charge transfer at water-carbon interfaces matters for photochemistry and for solar-energy and materials science, and this work points to atomic motion as a control knob. The text does not show how far the findings extend beyond this one model complex, so the wider relevance is uncertain.
- **Background needed**: - Charge transfer: light moves an electron from one part of a molecule or complex to another.
- Time-dependent density functional theory (TDDFT): a quantum-mechanical method for simulating how electrons respond to light.
- Ehrenfest dynamics: a way of letting electrons and atomic nuclei evolve together; multitrajectory versions run many nuclear paths to average over motion.
- Nonadiabatic coupling: the mixing between electronic energy levels when nuclei move, which allows jumps between electronic states.
- Vibronic spectra: absorption patterns that combine electronic transitions with vibrations of the atoms.
- Path-integral methods: a way to include quantum behaviour of nuclei (such as zero-point motion) in simulations.
- Harmonic vs anharmonic: harmonic sampling assumes simple spring-like vibrations; anharmonic includes realistic, non-spring-like motion. · level: research-level

<details><summary>Original abstract</summary>

We investigate light-induced charge transfer in a phenanthrene/water dimer complex using real-time time-dependent density functional theory (RT-TDDFT) coupled to multitrajectory Ehrenfest (MTEF) dynamics. The complex exhibits substantial large-amplitude nuclear motion that needs to be captured in the sampling of nuclear positions and momenta. We first benchmark sampling approaches for the isolated water dimer against path-integral methods, demonstrating that both anharmonic and quantum nuclear effects are essential for an accurate description of vibronic spectra. We find that quantum thermostat (QT) molecular dynamics offers an accurate and efficient description of these effects, whereas harmonic sampling leads to spurious low-energy spectral features. Our simulations on the phenanthrene/water dimer complex show that nuclear motion enables a reversal of the charge transfer after photoexcitation. By analysing the molecular-orbital populations and localization, as well as nonadiabatic coupling along selected trajectories, we establish that the hydrogen motion in one water molecule can have a decisive contribution to the charge-transfer reversal. We further establish that both adiabatic and nonadiabatic channels contribute to this process. Our results offer a deeper understanding of the nuclear motion mechanisms impacting charge transfer at water-carbon interfaces.

</details>

## Materials science

### [Geometry-Agnostic Atom Segmentation with Blob-Net](https://arxiv.org/abs/2612.17515)
*Austin C. Houston, Darel Pates, Elizabeth Heon et al.* · `cs.LG` · arXiv:2612.17515v1 · relevance 0.12

- **In one sentence**: Blob-Net is a deep learning model trained on simulated images of randomly scattered atoms rather than ordered lattices, aimed at locating atomic columns in transmission electron microscope images of structures with unknown or defective geometry.
- **In plain words**: Scientists use electron microscopes to take pictures of individual atoms in materials, and computer programs must then find where each atom sits. Existing programs work well on neat, repeating crystal patterns but often fail on irregular structures, such as grain boundaries or edges. This paper describes a program trained on fake images of atoms placed at random positions, so it does not assume a regular pattern.
- **Why it matters**: Atomic-scale defects like boundaries and edges often control how materials behave, and they are hard to measure with current tools. The text reports that the model stays competitive on regular lattices and improves results on irregular and defect structures, but the summary gives no detailed numbers, so the size of the gain is not clear from this text alone.
- **Background needed**: - Transmission electron microscopy (TEM): an electron beam passes through a thin sample to produce images that can resolve individual atomic columns.
- Segmentation: labeling which pixels in an image belong to a feature of interest, here the bright spots marking atom columns.
- Deep learning model: a neural network learned from many example images, rather than programmed with explicit rules.
- Periodic lattice: a crystal whose atoms repeat in a regular grid; the "geometry priors" are built-in assumptions about that grid.
- Defects: places where the regular atomic arrangement is broken, such as boundaries, edges, or missing atoms.
- Simulated training data: synthetic images generated by computer physics models, used because labeled real images are scarce. · level: research-level

<details><summary>Original abstract</summary>

Segmentation of atomic resolution images in transmission electron microscopy is a critical step for quantifying crystal structure and defects in materials. Deep learning models are regularly used to localize atomic columns in periodic lattices and known defect structures, but struggle to generalize to unknown structures. Here, we introduce Blob-Net, a deep learning model trained on simulated images of randomly placed atoms instead of atoms in a lattice. This training eliminates encoding crystal geometry priors into the network, resulting in a network that remains competitive on periodic lattices and improves model predictions on nonperiodic lattices and defect structures such as boundaries and edges. This new approach in atomic segmentation enables more robust analysis of unidentified atomic structures where interesting scientific phenomena may be present, and which are difficult to analyze reliably by other methods.

</details>

### [Field-dependent magnetic states in dipole-coupled halves within Fe$_3$O$_4$@SiO$_2$ nanoellipsoids](https://arxiv.org/abs/2612.18446)
*Tatiana Smoliarova, Patrick Steinkraus, Andr\'as Kov\'acs et al.* · `cond-mat.mtrl-sci` · arXiv:2612.18446v1 · relevance 0.10

- **In one sentence**: Electron tomography of a single Fe3O4@SiO2 nanoellipsoid, used to build a 3D micromagnetic model, shows that its two dipole-coupled ferrimagnetic halves spend a narrow field window in antiparallel alignment, a result confirmed by off-axis electron holography.
- **In plain words**: Tiny magnetic particles shaped like ellipsoids can be thought of as two magnetic halves separated by a thin gap. The researchers took a 3D reconstruction of one real particle, used it to simulate how its magnetism flips as an external field is swept, and then checked the predicted states with electron-based imaging. They found that a model built from the true 3D shape predicts a much narrower range of fields where the halves point in opposite directions than a model built from flat 2D pictures does.
- **Why it matters**: The work argues that small shape details, such as surface curvature and protrusions, can change how a magnetic particle reverses, so simplified 2D-based models may mispredict hysteresis. This matters for polycrystalline soft magnetic materials; the text does not claim specific applications, so the broader implications are a reasonable inference rather than a stated result.
- **Background needed**: - Magnetic hysteresis: the lag between a magnetic material's magnetization and an applied field as the field is swept up and down; the loop shape reflects how and when the magnetization flips.
- Ferrimagnet: a material whose neighboring magnetic moments point in opposite directions but do not fully cancel, as in magnetite (Fe3O4).
- Core-shell particle: a magnetic core (here Fe3O4) coated by a silica (SiO2) shell.
- Dipole-dipole coupling: the magnetic interaction between two magnetic regions, similar to how bar magnets attract or repel.
- Shape anisotropy: the preference of magnetization to align along a particle's long axis, set by its geometry.
- Electron tomography: reconstructing a 3D shape from many electron microscope images taken at different tilt angles.
- Micromagnetic simulation: computer modeling of magnetization on a fine grid, using the real geometry as input.
- Off-axis electron holography: an electron microscope technique that maps the magnetic field around a sample via phase shifts in the electron wave. · level: research-level

<details><summary>Original abstract</summary>

Field-dependent magnetic states in Fe$_3$O$_4$@SiO$_2$ nanoellipsoids arise from a two-halves morphology of the Fe$_3$O$_4$ core, which consists of two dipole-dipole-coupled ferrimagnetic halves separated by a narrow gap. Here, electron tomography is used to reconstruct the three-dimensional morphology of an individual Fe$_3$O$_4$@SiO$_2$ nanoellipsoid and to generate a digital twin for micromagnetic simulations of magnetic states along the corresponding hysteresis loop. The tomography-derived model reveals a substantially narrow field interval over which the two halves adopt an antiparallel magnetization configuration compared with a manually constructed model based on two-dimensional TEM projections. The reversal process is governed by the interplay between dipole-dipole coupling and the shape anisotropy of the two ferrimagnetic halves, while surface curvature and geometrical protrusions locally modify the demagnetizing field and influence the magnetization-reversal pathway. Guided by the simulated hysteresis loop, off-axis electron holography measurements were performed on an individual nanoellipsoid and experimentally resolved the parallel and antiparallel magnetic configurations. The results demonstrate that minor geometrical features can substantially alter the magnetization-reversal pathway, emphasizing the importance of realistic three-dimensional particle geometries for accurately describing hysteresis and magnetization reversal in polycrystalline soft magnetic materials.

</details>

## Soft matter and polymers

### [Shock Behavior in 3D Non-Convex Granular Materials](https://arxiv.org/abs/2612.17660)
*Jibril Coulibaly, Joel T. Clemmer, Robert Buarque de Macedo* · `cond-mat.soft` · arXiv:2612.17660v1 · relevance 0.21

- **In one sentence**: A numerical study of how shock waves travel through jammed packings of spherical and non-convex cross-shaped 3D grains, using a bonded-particle simulation that models elastic deformation.
- **In plain words**: This paper simulates what happens when a sharp impact sends a shock wave through a pile of tiny grains, the kind of material that could be used as a cushion. The authors compared ordinary round grains with grains shaped like crosses, which have interlocking, non-convex outlines. They report that shocks move more slowly through the cross-shaped grains, that faster shocks lose more of their strength, and that the peak pressure passing through a cross-shaped section is lower than through round grains.
- **Why it matters**: The results suggest that grain shape could be a design lever for shock absorbers, which matters for protective materials. The text only covers simulations, so how well these findings carry over to real physical materials is not shown here.
- **Background needed**: - Granular material: a collection of separate solid particles, like sand, gravel or packed beads.
- Jammed packing: grains pressed together so tightly that they resist flowing and form a rigid-like mass.
- Shock wave: a sharp front of compression that travels through a material faster than ordinary sound waves in a gentle disturbance.
- Non-convex shape: a shape with inward dents or arms, so a straight line between two points on it can pass outside the shape (like a cross or a star).
- Bonded particle method: a simulation technique that links small pieces of each grain together so the grain can squash and spring back elastically.
- Attenuation: the weakening of a wave as it travels through a material. · level: research-level

<details><summary>Original abstract</summary>

We numerically investigate shock propagation in granular materials composed of spherical and non-convex cross-shaped grains with the motive of designing granular shock absorbers. We leverage a bonded particle method to simulate elastic deformation and non-spherical 3D grain morphologies. Packings of jammed grains compressed across a range of pressures are impacted at various speeds to study shock propagation. We find that shock speed is highly pressure- and shape-dependent, with shocks traveling slower in cross-shaped grains. Surprisingly, faster shocks experience greater attenuation across grain morphologies given constant shock energy. Further, we find the maximum pressure transmitted through a section of material composed of cross-shaped grains is less than that of spherical grains. Such results suggest engineered non-convex granular materials can provide better shock absorption capabilities over more traditional spherical grains. The methods developed in this report can rapidly test the shock-absorption capability of arbitrary grain shapes.

</details>

### [Polydispersity manifestation on conformational properties of star polymers](https://arxiv.org/abs/2612.18402)
*Ostap Kalyuzhnyi, Khristine Haydukivska* · `cond-mat.soft` · arXiv:2612.18402v1 · relevance 0.11

- **In one sentence**: Simulations and a continuous-chain model show that arm-length polydispersity (Schulz-Zimm distributed arms) increases the size ratio g_c and asphericity A_d of star polymers, with stronger effects at higher arm number f, and that lattice MC, coarse-grained MD and DPD agree quantitatively.
- **In plain words**: Star polymers are molecules with several chains (arms) joined at one central point. In real samples the arms are not all the same length, and this paper asks whether the usual shape rules for ideal star polymers still hold when that variation is included. The authors used a theoretical model and three different computer simulation methods, and found that the uneven arm lengths make the molecules relatively larger and less round, more so when there are more arms.
- **Why it matters**: Most theory and simulation of star polymers assumes identical arms, while real synthesized stars are polydisperse, so this checks whether the shape "universality" idea survives that realistic complication. The agreement across three independent simulation methods is the main reason to trust the comparison; the text does not say how far these results carry to other conditions.
- **Background needed**: - Star polymer: a central junction with f polymer chains (arms) radiating out.
- Polydispersity: variation in molecular size among molecules; here, variation in arm length.
- PDI (polydispersity index): ratio of weight-average to number-average molecular weight; PDI = 1 + 1/k.
- Schulz-Zimm distribution: a standard probability distribution used to describe polymer chain lengths, controlled by parameter k.
- Size ratio g_c: a measure of how compact the star is compared with a linear chain of the same size.
- Asphericity A_d: a measure of how far the overall shape departs from a perfect sphere.
- Conformational universality: the idea that shape measures take the same values regardless of the detailed model used.
- Simulation methods: lattice Monte Carlo (random moves on a grid), molecular dynamics (Newtonian motion of coarse-grained beads), and dissipative particle dynamics (soft beads with friction and noise). · level: research-level

<details><summary>Original abstract</summary>

We study the influence of arm-length polydispersity on conformational properties of star-shaped polymers, focusing on the size ratio $g_c$ and asphericity $A_d$. The molecular weight (number of monomers) for each of the arms is sampled from the Schulz Zimm distribution, characterized by the dispersity parameter $k$ ($\text{PDI} = 1 + 1/k$). We use the continuous chain model approach as well as three distinct simulation methods: lattice Monte Carlo (MC), coarse-grained molecular dynamics (MD), and dissipative particle dynamics (DPD) in order to test whether conformational universality holds in the presence of polydispersity. We find that all methods used are in good quantitative agreement with one another. Our results demonstrate that polydispersity leads to the increase of both the relative size of the polymer and conformational asymmetry, with a stronger effect for stars with a larger number of arms $f$.

</details>

## AI for chemistry and materials

### [Pretrained Machine Learning Potential Descriptors Improve NMR Shielding Predictions for Large Molecules](https://arxiv.org/abs/2612.17999)
*Ryoichi Uchiyama, Yuya Nakajima, Yuta Tanaka et al.* · `physics.chem-ph` · arXiv:2612.17999v1 · relevance 0.25

- **In one sentence**: A graph neural network that uses atomic descriptors from pretrained machine learning interatomic potentials (eSEN) as node features predicts isotropic 13C and 1H NMR shielding constants more accurately than the same network without those descriptors, including on 17 larger molecules checked against DFT references.
- **In plain words**: The paper looks at how to predict the NMR (nuclear magnetic resonance) signals that chemists use to identify molecules, specifically the carbon and hydrogen signals, for larger molecules than a model was trained on. The authors train a neural network on small molecules and feed it "fingerprints" of each atom taken from another AI model that was pretrained to describe atomic forces. With these fingerprints, the predictions were closer to reference calculations for carbon, on 17 molecules with up to 136 heavy atoms, but a simpler local baseline was better for hydrogen on 11 of them.
- **Why it matters**: Accurate NMR prediction for large molecules like drugs and natural products could help check structures without lab measurements, though the text reports only computational comparisons and gives no experimental validation. The reported gains are for carbon; hydrogen results were mixed, so the approach is not uniformly better.
- **Background needed**: - NMR shielding constant: a computed number describing how the electrons around a nucleus shield it from a magnetic field; it is converted to a chemical shift in ppm, the quantity chemists see in spectra.
- 13C and 1H: carbon-13 and hydrogen-1 nuclei, the two most common NMR probes of organic molecules.
- Density functional theory (DFT): a quantum-mechanical calculation method used here as the reference "ground truth."
- Graph neural network (GNN): a model that works on a molecule as a network of atoms (nodes) and bonds or distances (edges).
- E(n)-equivariant: the model's predictions transform consistently under rotation and translation of the molecule, as physics requires.
- Machine learning interatomic potential: a fast AI model trained to mimic expensive quantum calculations of forces between atoms; its internal descriptors are reused here.
- QM9NMR: a public dataset of small molecules with computed NMR values, used for training.
- MAE (mean absolute error) in ppm: the average size of the prediction error; lower is better.
- Heavy atom: any non-hydrogen atom; a size measure for molecules. · level: research-level
- Matched keywords: molecule

<details><summary>Original abstract</summary>

To predict isotropic $^{13}$C and $^{1}$H nuclear magnetic resonance (NMR) shielding constants in larger molecules, we trained an E(n)-equivariant graph neural network (EGNN) on small molecules from QM9NMR, using atomic descriptors from pretrained machine learning interatomic potentials as node features and pairwise descriptor similarities and distances as edge features. With descriptors from the equivariant Smooth Energy Network (eSEN), the model gave a lower mean absolute error (MAE) than the EGNN without descriptors for both nuclei on the QM9NMR test set and all four external data sets, reducing the $^{13}$C MAE from 16.33 to 1.69 ppm for 12 drug molecules. Against density functional theory reference values calculated here for 17 molecules with 25-136 heavy atoms, EGNN-eSEN gave smaller errors for both nuclei in every molecule (per-molecule $^{13}$C MAEs averaged over two training runs, 1.7-20.4 ppm versus 34.5-327 ppm for the EGNN without descriptors). EGNN-eSEN gave $^{13}$C MAEs below 6 ppm for 14 molecules, including gramicidin A (136 heavy atoms), and lower $^{13}$C MAEs than a baseline with local edges and local geometric features for all 17 molecules, whereas the local baseline gave lower $^{1}$H MAEs for 11.

</details>

### [Not How Much, but Where: A Jump-Process Theory of Probability Redistribution and Convergence in Generative Models](https://arxiv.org/abs/2612.18355)
*Nagesh B. E., Jagannath Mondal* · `physics.chem-ph` · arXiv:2612.18355v1 · relevance 0.21

- **In one sentence**: The paper shows that any generative probability path can be rewritten as an effective jump process, and uses this to split the rate of change of the KL divergence into a redistribution activity term and a redistribution effectiveness term, tested on four model families trained on Trp-cage conformations.
- **In plain words**: AI models that create images, molecules, or protein shapes often start from random noise and gradually reshape it into realistic data. This paper offers a common way to describe that reshaping, even though different model types describe it in different languages. The authors report that convergence toward the target is governed mainly by whether probability moves in the right direction, not by how much it moves, and that for several model types this effect is concentrated in a middle-to-late stretch of the sampling process.
- **Why it matters**: A model-agnostic diagnostic could help compare generative models and show where extra sampling effort is useful, which matters for AI-driven molecule and materials design. The text reports results only on one protein miniature (Trp-cage) and four model families, so how far the findings generalise is not shown here.
- **Background needed**: - Generative models: AI systems that learn a data distribution and produce new samples from it.
- Diffusion and flow matching: two families that turn noise into data step by step, one via denoising and one via continuous transport.
- Probability density: a function saying how likely different outcomes are; "marginal densities" are these at each time step.
- Kullback–Leibler (KL) divergence: a measure of how far one probability distribution is from another; lower means closer.
- Jump process: a random process where changes happen in sudden hops between states, here used as an equivalent picture of the sampling path.
- Trp-cage: a small protein used as a benchmark for conformational (shape) distributions. · level: research-level
- Matched keywords: protein

<details><summary>Original abstract</summary>

Diffusion, flow-matching, transition-matching and generator-matching models generate images, molecules and protein conformations by gradually transforming noise into data. Each family, however, describes this transformation in its own language (stochastic denoising, continuous transport or discrete transitions), so there is no common way to ask how much probability a model moves during sampling, and whether that movement brings it closer to the target. Here we show that any generative probability path can be represented exactly by an effective jump process, in which probability hops from regions whose density is falling to regions whose density is rising. Requiring only the marginal densities, it yields an exact factorization of the rate of change of the Kullback--Leibler divergence into a redistribution activity, which measures how much probability is moved, and a redistribution effectiveness, which measures whether it is moved in the right direction. Applying the theory to four model families trained on the conformational ensemble of the Trp-cage miniprotein, we find that convergence is controlled by effectiveness rather than activity and, for flow, transition and generator matching, is concentrated in a well-defined window at intermediate-to-late sampling times. The framework provides a model-agnostic diagnostic for comparing generative models and for deciding where sampling effort matters.

</details>

## Biochemistry

### [Discovery of BRD1535 as a novel EfpA inhibitor and molecular insight into its mechanism of inhibition in Mycobacterium tuberculosis](https://www.biorxiv.org/content/10.64898/2026.12.10.773018v1)
*Khandelwal, N. K.; Seka, D. J.; Ulrich, R. J. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.10.773018 v1 · relevance 0.08

- **In one sentence**: A chemical-genetic profiling study identifies BRD1535, a 4-amino 5-azaindole, as an inhibitor of the essential Mycobacterium tuberculosis membrane transporter EfpA, and reports a 3.1 Å cryo-EM structure showing it binds the transporter's outer vestibule to block substrate exit.
- **In plain words**: Tuberculosis still needs new drugs, and this paper describes a small molecule called BRD1535 that appears to shut down a pump-like protein, EfpA, in the tuberculosis bacterium. The researchers used a screening approach that looks at how bacteria respond to chemicals to find the compound, then confirmed the target with genetic, biochemical and structural methods. A detailed 3D picture of the drug bound to the protein shows where it sits and how it blocks the protein's channel.
- **Why it matters**: Tuberculosis is a major cause of death from a single infectious agent, so new drug scaffolds and new bacterial targets are useful to know about. The paper's main claim is about the mechanism and binding site of this one compound; its value for actual drug development is not shown in the text.
- **Background needed**: - Mycobacterium tuberculosis (Mtb): the bacterium that causes tuberculosis.
- Membrane transporter: a protein embedded in the cell membrane that moves molecules in or out of the cell; EfpA is described as essential to the bacterium.
- Small molecule / inhibitor: a drug-like chemical that slows or blocks a protein's function.
- PROSPECT: a screening platform that tests chemicals against bacterial strains engineered to vary in key protein levels, to find which target a compound hits.
- Perturbagen Class (PCL) analysis: a way of grouping chemicals by their characteristic response patterns, so an unknown compound's likely mechanism can be inferred.
- Cryo-EM: electron microscopy of frozen samples that yields near-atomic 3D structures; 3.1 Å (angstrom) is about 3.1 ten-billionths of a metre, a fine resolution.
- Substrate translocation path: the channel through which the transporter moves its cargo. · level: research-level

<details><summary>Original abstract</summary>

Tuberculosis remains a leading cause of death from a single infectious agent, and new small molecules directed against Mycobacterium tuberculosis (Mtb) are urgently needed. Chemical-genetic interaction profiling using the PROSPECT (PRimary Screening Of Strains to Prioritize Expanded Chemistry and Targets) platform, combined with Perturbagen Class (PCL) analysis of PROSPECT signatures, provides a systematic route to identifying novel chemical scaffolds against established targets, with mechanism of action (MOA) encoded within the profiles. Here we applied this approach to identify BRD1535, a 4-amino 5-azaindole and novel inhibitor of the essential membrane transporter EfpA in Mtb. Using genetic, biochemical, and structural approaches, we confirmed EfpA as the cellular target of BRD1535. We further defined the mechanism of inhibition and determined a 3.1 [A] cryo-EM structure of the BRD1535-EfpA complex, revealing that BRD1535 binds within the outer vestibule of the transporter, thereby blocking the substrate translocation path to the extracellular side. This structure provides a molecular explanation for BRD1535 recognition and inhibition of EfpA and distinguishes its binding mode from that of previously described EfpA inhibitors. Together, these findings expand the chemical space available for targeting EfpA and illustrate how chemical-genetic profiling, integrated with structural biology, can accelerate the discovery and mechanistic characterization of new antibacterial agents against essential novel bacterial targets.

</details>

### [Cholesterol deficiency in C. elegans activates MAPKmt signaling to preserve mitochondrial homeostasis](https://www.biorxiv.org/content/10.64898/2026.12.08.772240v1)
*Ben Hamo, O.; Trabelcy, B.; Rani, R. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.08.772240 v1 · relevance 0.05

- **In one sentence**: In C. elegans, cholesterol deficiency activates the mitochondrial p38 MAPK stress pathway (MAPKmt) via KLF-2, with the C4-methyl sterol branch implicated, alongside cardiolipin increases, a succinate-to-fumarate TCA-cycle bottleneck, and HIF-1 pathway induction.
- **In plain words**: Cells need cholesterol, and a shortage triggers wide-ranging changes in an animal's body. This study used the roundworm C. elegans to ask how a cholesterol shortage affects the cell's power-producing mitochondria. The authors found that low cholesterol switches on a protective stress-signaling pathway in the mitochondria, and they traced some of the chemical changes that go with it.
- **Why it matters**: It links cholesterol supply directly to mitochondrial health and energy metabolism, which may matter for understanding diseases involving cholesterol or mitochondria. The text does not show whether these findings apply beyond worms, so that connection remains unclear.
- **Background needed**: - Cholesterol: a fat-like molecule that builds cell membranes and is a precursor of steroid hormones.
- Mitochondria: the parts of a cell that release energy from food; they have their own stress-response signals.
- MAPK pathway: a chain of proteins that relays stress signals inside a cell; MAPKmt is its version acting in mitochondria.
- Transcription factor: a protein that switches genes on or off; KLF-2 and HIF-1 are two such proteins here.
- Cardiolipin: a fat that sits in the inner membrane of mitochondria.
- TCA cycle: a series of chemical steps in mitochondria that generate energy; succinate and fumarate are intermediate molecules in it.
- C. elegans: a tiny transparent roundworm widely used in biology research. · level: research-level

<details><summary>Original abstract</summary>

Cholesterol deficiency (CD) elicits broad physiological responses, yet the mechanisms underlying these responses remain poorly understood. By combining transcriptomic and genetic analyses in C. elegans, we found that CD activates the protective mitochondrial p38 MAPK stress pathway, MAPKmt, and identified KLF-2 as a previously unrecognized downstream transcription factor in this pathway. A targeted chemical screen revealed that the C4-methyl sterol branch of cholesterol metabolism regulates MAPKmt activation independently of steroid hormone function. Lipidomic profiling of CD animals showed increased cardiolipin, suggesting inner mitochondrial membrane remodeling, while metabolomic profiling identified a TCA-cycle signature consistent with a bottleneck at the succinate-to-fumarate step. HIF-1 target gene induction and increased sensitivity of hif-1 mutants to cholesterol deficiency suggest that succinate accumulation activates a protective HIF-1 response. Together, these findings define a mitochondrial stress-response mechanism linking cholesterol availability to mitochondrial homeostasis, as reflected in the metabolic and energetic state of animals.

</details>

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

### [Leveraging Canopy Position to Reveal Regulators of Photosynthesis in Energy Sorghum](https://www.biorxiv.org/content/10.64898/2026.12.10.772986v1)
*DeSilva, K. K.; Pelech, E. A.; Singh, A. et al.* · `systems biology` · bioRxiv doi:10.64898/2026.12.10.772986 v1 · relevance 0.19

- **In one sentence**: Field study of five energy sorghum accessions comparing upper and lower canopy leaves under shaded and sunlit conditions, combining physiology, gene expression and a gene regulatory network to rank transcription factors predicted to influence photosynthesis traits.
- **In plain words**: Crops grown densely in fields have leaves at different heights that get different amounts of light, and their photosynthesis (the process of turning sunlight into sugar) varies accordingly. The authors sampled leaves from sunlit and shaded rows and from upper and lower canopy positions in five sorghum varieties grown in the field. They measured photosynthesis and gene activity, then built a map of which regulatory genes might control the photosynthesis-related traits.
- **Why it matters**: Photosynthesis in lower, shaded leaves limits how much biomass a bioenergy crop can produce, so knowing which regulators control it could point to targets for breeding or engineering. The text reports some lab tests supporting specific predicted regulators, but whether these translate into higher yield is not shown here.
- **Background needed**: - Photosynthesis: the leaf process that converts light, water and carbon dioxide into sugars.
- Canopy: the layer of leaves across a crop's height; upper leaves get more light than lower ones.
- Stomatal conductance: how open the leaf pores are, which controls gas exchange.
- Gene expression: how actively a gene is switched on to make its product; measured here as RNA levels.
- Transcription factor (TF): a protein that switches other genes on or off, so TFs sit at the top of regulatory networks.
- Gene regulatory network: a map of which TFs are predicted to control which genes.
- DAP-seq: a lab assay testing which DNA sequences a TF binds to in a test tube.
- Mutants: plants with a disrupted gene, used to see what that gene does. · level: research-level

<details><summary>Original abstract</summary>

Energy sorghum (Sorghum bicolor) is a C bioenergy crop whose productivity relies on photosynthesis throughout the canopy. Yet the regulatory networks coordinating photosynthesis across canopy positions remain largely unknown. In five accessions of field-grown energy sorghum, we sampled upper and lower canopy leaves from shaded and sunlit rows to separate the effects of light and leaf age on photosynthesis. Photosynthetic efficiency was jointly shaped by light and leaf age, whereas stomatal conductance was primarily driven by genotype. Likewise, gene expression was governed by both light and leaf age, with photosynthesis-related genes downregulated in shaded leaves. Integrating gene expression and physiology, we built a gene regulatory network and ranked transcription factors (TFs) by their predicted influence on photosynthetic traits. In vitro TF-binding assays (DAP-seq) supported network-predicted targets of SbEREB109, SbbHLH102 and SbMYB103 within trait subnetworks, and mutants of SbARR29, SbWHIRLY2, SbC3H27 and SbGLK14 were altered in traits they were predicted to regulate. Together, our work maps the regulatory network underlying light-limited photosynthesis across the sorghum canopy and illustrates how trait-focused network analysis can identify putative regulators of complex photosynthetic traits to target for improving productivity.

</details>

### [Structure-based prediction of kinase signalling across evolution](https://www.biorxiv.org/content/10.64898/2026.12.10.772706v1)
*Basu, S.; Zielinski, M.; Assael, Y. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.10.772706 v1 · relevance 0.09

- **In one sentence**: AlphaFold Kinome (AFK) is an AlphaFold 3-derived model that predicts kinase-substrate interactions from 3D structure, with calibrated probabilities and site-level trust scores, and transfers zero-shot across eukaryotic species.
- **In plain words**: Cells control their behaviour through chains of enzymes called kinases, which attach phosphate tags to other proteins. Most of the places where these tags are added have no known kinase, because finding out experimentally is slow. This paper describes a computer model that predicts which kinase acts on which protein site using 3D shapes rather than only experimental binding profiles, and it reports that the model outperforms the comparison methods it was tested against for serine and threonine sites.
- **Why it matters**: Many phosphorylation sites lack an assigned kinase, so a predictor that also gives a reliability score and works across species could help researchers prioritise experiments and map signalling in organisms with little profiling data. The text reports in vivo validation of some predicted mitotic substrates, but the wider claims about agentic analyses and cross-species use rest on the authors' reported results, which I could not check from this abstract alone.
- **Background needed**: - Protein kinases: enzymes that add phosphate groups to other proteins, switching them on, off, or relocating them.
- Phosphosite: a specific amino acid (serine, threonine, or tyrosine) on a protein that can take a phosphate tag.
- Kinase-substrate interaction (KSI): the pairing of a kinase with a protein site it modifies.
- Position-specific scoring matrix: a traditional prediction tool that scores short sequence motifs one position at a time, assuming each position acts independently.
- AlphaFold: a deep-learning system that predicts 3D protein structures from sequence.
- Zero-shot transfer: applying a model to new cases (here, other species) without retraining on them.
- Calibrated probability: a predicted likelihood that matches how often such predictions are actually correct.
- In vivo: tested inside living organisms. · level: research-level

<details><summary>Original abstract</summary>

Cellular signalling networks enable eukaryotic cells to process information and coordinate decisions. Central to these networks are protein kinases, enzymes that phosphorylate specific substrates to modulate their activity, localisation and interactions in response to stimuli. Mapping kinase-substrate interactions (KSIs) remains challenging because experimental characterisation is laborious. This has left most phosphosites without a known kinase. Existing predictors rely largely on experimentally derived position-specific scoring matrices, which assume positional independence within short motifs, cannot score kinases without experimental profiling and lack reliability scores. Here we present AlphaFold Kinome (AFK), an AlphaFold 3-derived architecture that predicts KSIs from 3D structural representations. By capturing active-site complementarity and distal selectivity determinants, AFK outperforms peptide-specificity screens and sequence-based deep-learning models in recovering serine/threonine KSIs. Alongside calibrated interaction probabilities, AFK provides site-level trust scores separating high-confidence from uncertain phosphosites. Integrating AFK predictions into agentic analyses can help interpret signalling associations in vivo. Cross-species predictions transfer zero-shot across divergent eukaryotes, recovering canonical pathways in fission yeast and identifying unannotated mitotic substrates validated in vivo. We release kinome-wide predictions across human and five model organisms in the AlphaFold Protein Structure Database for systematic interrogation of eukaryotic signalling.

</details>

## Neuroscience

### [Excitatory and inhibitory spike timing dependent plasticity shape motif evolution and computations in recurrent networks](https://www.biorxiv.org/content/10.64898/2026.12.07.772138v1)
*Mobille, Z.; Singhal, N.; Linkel, L. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.07.772138 v1 · relevance 0.07

- **In one sentence**: A mean-field theory extends prior work on excitatory spike-timing-dependent plasticity in 1- and 2-synapse motifs to excitatory-inhibitory recurrent networks with both eSTDP and iSTDP, driven by spatially correlated stimuli, and checks predictions against Erdős–Rényi simulations and connectomes of rat visual cortex and fly central complex.
- **In plain words**: Brain circuits are made of excitatory and inhibitory neurons whose connections strengthen or weaken depending on the relative timing of their spikes. This paper asks how that timing-based rewiring reshapes small connection patterns (two-synapse "motifs") when both cell types learn and when the input signals are correlated rather than independent. The authors use a mathematical theory, check it against simulated random networks, and apply it to wiring maps from rat visual cortex and fly central complex.
- **Why it matters**: It addresses how learning rules for inhibitory connections, which have been less studied than excitatory ones, and realistic input correlations together determine the small-scale wiring and computations of networks. The text reports that small correlations can change the outcome compared with independent stimuli, but the broader biological implications are stated as possibilities rather than established.
- **Background needed**: - Recurrent network: neurons whose outputs feed back into each other, forming loops.
- Excitatory vs inhibitory neurons: excitatory ones push neighbours to fire; inhibitory ones suppress them.
- Spike-timing-dependent plasticity (STDP): a synapse strengthens or weakens depending on whether the sending neuron fires just before or just after the receiving neuron.
- Motif: a small recurring wiring pattern, here involving one or two synapses.
- Mean-field theory: a simplified mathematical description that tracks average behaviour instead of every neuron.
- Spatial correlation in stimuli: nearby inputs tend to carry similar signals.
- Erdős–Rényi network: a random graph used as a simple baseline network. · level: research-level

<details><summary>Original abstract</summary>

Networks of excitatory and inhibitory neurons (E-I networks) in the brain exhibit non-random structure and are dynamic at the level of both neural activity and plastic synapses. Spike-timing dependent plasticity (STDP) is a powerful mechanism for enabling computations and creating favorable dynamical regimes in small circuits and large networks. It has been shown that excitatory STDP (eSTDP) is able to modify the structure of recurrent neural networks at the level of large neural assemblies as well as in local microcircuits or "motifs" of neurons connected by one or two synapses, embedded in the larger network. Our understanding of the effects that inhibitory STDP (iSTDP) has on the resulting dynamics of 2-synapse motifs in recurrent E-I networks, however, is comparably limited. To this end, we extend a previously developed mean-field theory for 1- and 2-synapse motif evolution in purely excitatory networks with eSTDP receiving uncorrelated stimuli to the case of E-I networks with both excitatory and inhibitory STDP that are driven by stimuli with varying degrees of spatial correlations. We find that small amounts of correlation in the external stimulus can induce qualitatively different outcomes for the evolution of two-synapse motif strengths, as compared to the case of independent stimuli. The direction of these motif strength dynamics are shown to depend on the frequency of underlying motifs in the network's topology. Our theory agrees with simulations on Erd[o]s--Renyi networks and predicts motif strength dynamics in networks with more realistic topologies including rat visual cortex and fly central complex. The anatomical changes induced by plasticity are shown to be associated with changes to local and global computations by the network. Altogether, our results reveal how cell-type specific plasticity, stimulus correlations, and network topology jointly shape the evolution of motifs and their associated computations in recurrent networks, providing insight into how biological learning and naturalistic stimulus statistics sculpt synaptic connectivity, and in turn, influence network computation.

</details>

### [The catechol structure of catecholamines rescues memory and synaptic function by reducing amyloid burden in an Alzheimer's disease mouse model](https://www.biorxiv.org/content/10.64898/2026.12.08.772097v1)
*Hernandez-Ortiz, E.; Galvez-Marquez, D. K.; Landa-Navarro, L. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.08.772097 v1 · relevance 0.07

- **In one sentence**: In 12–14-month-old 3xTg-AD mice, systemic catechol treatment for 20 days reduced hippocampal amyloid-beta, improved spatial memory and Schaffer collateral-CA1 synaptic plasticity, and raised basal extracellular dopamine, with acute intrahippocampal catechol or dopamine also lowering amyloid-beta within 24 hours.
- **In plain words**: This study asks whether a chemical building block found in brain signalling molecules, the catechol group, can help in an Alzheimer's mouse model. Mice with Alzheimer's-like changes received catechol for 20 days, and the researchers measured amyloid protein build-up, memory in a maze-type task, electrical signalling between brain cells, and dopamine levels. They report lower amyloid, better memory and restored signalling, but the text gives few details on how these were measured.
- **Why it matters**: Most Alzheimer's work focuses on removing amyloid; this paper links amyloid reduction to a functional gain in memory and synapse activity in one animal model. It is a preclinical mouse study, so whether it applies to people is unknown, and the abstract provides only a summary without full methods or statistics.
- **Background needed**: - Alzheimer's disease: a brain disorder marked by build-up of amyloid-beta protein clumps and loss of connections between nerve cells (synapses).
- 3xTg-AD mice: a genetically altered mouse strain that develops Alzheimer's-like amyloid and memory problems.
- Catecholamines: brain chemical messengers (such as dopamine) involved in attention, learning and memory; they share a catechol chemical group.
- Synaptic plasticity: the strengthening or weakening of connections between neurons, thought to underlie learning; the Schaffer collateral-CA1 pathway is a standard hippocampal test circuit.
- In vitro: experiments done in a lab dish rather than a living animal.
- Dopamine (extracellular): the amount of dopamine present outside cells in the hippocampus, a memory-related brain region. · level: research-level

<details><summary>Original abstract</summary>

Aims: Recent advances in immunotherapy for Alzheimer's disease (AD) have demonstrated the feasibility of reducing amyloid-beta deposits. Expanding strategies that integrate amyloid modulation with synaptic support may further enhance functional outcomes. Endogenous molecules capable of modulating amyloid-beta; aggregation represent a promising approach. Catecholamines, regulators of cognition and synaptic plasticity, contain a catechol moiety shown in vitro to interfere with amyloid-beta; aggregation and other misfolded proteins. Whether these effects translate into effective amyloid-beta; reduction and cognitive improvement in preclinical AD models remains unclear. Objective: To evaluate the effects of systemic catechol treatment on amyloid-beta; burden and memory performance in the triple transgenic AD (3xTg-AD) old mouse model. Methods: Experiments were conducted in 12-14-month-old 3xTg-AD mice and wild-type controls. 3xTg-AD mice received systemic catechol treatment for 20 days 3xTg-AD mice received systemic catechol treatment for 20 days. Hippocampal amyloid-beta; burden, spatial memory, synaptic plasticity in the Schaffer collateral-CA1 pathway, and basal hippocampal extracellular dopamine levels were assessed. In a complementary acute experiment, catechol or dopamine was infused directly into the hippocampus, and local amyloid-beta; burden was quantified 24 hours later. Results: Systemic catechol treatment reduced hippocampal amyloid-beta; levels, improved spatial memory, restored synaptic plasticity in a dose-dependent manner, and increased basal hippocampal extracellular dopamine. Intrahippocampal catechol or dopamine reduced amyloid-beta; accumulation within 24 hours. Conclusions: Catechol decreases amyloid pathology while enhancing catecholaminergic activity to support cognitive function, representing a therapeutic strategy linking amyloid reduction with functional recovery.

</details>

## Genetics and genomics

### [Environment associations and genetic diversity reveal vulnerability to global change for a widespread tree species at risk](https://www.biorxiv.org/content/10.64898/2026.12.10.772959v1)
*LoPiccolo, K. R.; Touchette, L.; Smith, Z. C. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.10.772959 v1 · relevance 0.15

- **In one sentence**: Population genomics of black ash (Fraxinus nigra, 76,195 SNPs from ddRADseq) integrates above- and below-ground environmental gradients with genetic diversity, inbreeding and effective population size to project genomic offset and rank populations by genetic vulnerability to climate change.
- **In plain words**: This study looks at black ash, a wetland tree in North America that is critically endangered and under pressure from climate change and an invasive beetle, the emerald ash borer. The researchers measured genetic differences across the tree's range and linked them to both air-based climate and soil/ground moisture conditions. They found that the eastern populations, especially in Nova Scotia and Newfoundland, face the largest projected mismatch with future conditions and also show lower genetic diversity and signs of reduced ability to adapt.
- **Why it matters**: Conservation planners need to know which populations are least able to cope with a changing climate, and this paper offers a region-by-region ranking that combines genetic health with projected environmental mismatch. Its finding that below-ground (soil moisture) conditions can change projections is relevant to how similar vulnerability assessments are built for other species, though the text does not show how well the index performs beyond this one species.
- **Background needed**: - Genomic offset: a estimate of how far a population's current genetic makeup is from what would be best suited to future conditions, based on the link between genes and environment.
- SNPs: single-letter DNA differences across the genome, used as genetic markers; ddRADseq is a method for sequencing a reduced set of these markers across many individuals.
- Genetic diversity and inbreeding: lower diversity and more inbreeding usually mean a population has fewer options for adapting through natural selection.
- Effective population size: a measure of how many individuals effectively contribute genes to the next generation; small values signal higher risk of losing genetic variation.
- Above- vs below-ground environment: air climate (temperature, precipitation) versus soil and water conditions in the root zone.
- Emerald ash borer: an invasive insect that kills ash trees and is a major threat to black ash. · level: research-level

<details><summary>Original abstract</summary>

Predicting population genetic vulnerability to climate change requires quantifying genotype-environment relationships and assessments of the evolutionary potential populations may have to modify those relationships. These assessments often emphasize the relationship between standing genetic variation and above-ground climatic gradients to project genomic offset. However, integrating above- and below-ground genotype-environment associations with estimates of evolutionary potential may identify populations where environmental mismatch coincides with reduced adaptive capacity. Critically endangered black ash (Fraxinus nigra), a widespread, foundational wetland tree threatened by climate change and the invasive emerald ash borer, provides a model system to investigate how integration of population genomics with above- and below-ground environments can identify populations of conservation concern. We characterized genomic structure and population genetic diversity for black ash across its distribution using 76,195 SNPs from ddRADseq. We evaluated the contributions of above- and below-ground environmental gradients to genomic variation and used those relationships to project potential genomic offset under future climates. To identify priorities for regional species conservation, we developed a population genetic vulnerability index combining genetic diversity, inbreeding, effective population size, and genomic offset projections. Genomic structure followed a longitudinal gradient, with above- and below-ground environments influencing the distribution of genomic variation. Below-ground gradients increased the discrepancy between genomic composition projections, particularly in the species' northeastern range, indicating that inclusion of below-ground gradients can modify above-ground genomic turnover projections. Genomic offset was greatest in eastern populations, particularly in Nova Scotia and Newfoundland, where contemporary genomic composition was associated with moisture gradients and is projected to change. These populations also exhibited reduced genetic diversity, smaller effective population size, and increased inbreeding, suggesting reduced evolutionary potential. Overall, integrating population genetic metrics with genomic offset identified populations and regions where limited evolutionary potential coincided with mismatch to future environmental change, informing conservation action for a widespread species at risk.

</details>

### [Comprehensive Performance Evaluation of Emerging Long-Read Sequencing Technologies](https://www.biorxiv.org/content/10.64898/2026.12.11.773206v1)
*Wang, Y.; Cao, S.; Wang, H. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.11.773206 v1 · relevance 0.10

- **In one sentence**: A benchmark of CycloneSEQ against Oxford Nanopore and PacBio HiFi long-read sequencing on the HG002 reference genome, comparing read quality, alignment, variant calling (SNVs, indels, structural variants), haplotype phasing, and sequencing depth.
- **In plain words**: This paper compares three ways of reading long stretches of DNA, one of them a newer platform called CycloneSEQ, using a well-studied reference human sample. The researchers checked how well each platform finds different kinds of genetic differences and how long the stretches of DNA they can assemble on one chromosome copy tend to be. They found the three platforms performed broadly similarly, with CycloneSEQ producing the longest phase blocks while HiFi was most accurate at reads and small insertions and deletions.
- **Why it matters**: Choosing the right sequencing platform and depth affects how reliably genetic variants, including large structural changes in medically relevant genes, can be detected. The reusable benchmarking framework may help labs make that choice, though the results come from a single reference sample and the text does not show how they carry over to patient samples.
- **Background needed**: - Long-read sequencing reads DNA in pieces thousands to millions of letters long, which helps resolve repeats and large rearrangements.
- HG002 is a standard reference human genome sample used to test sequencing methods against a known answer.
- F1 score is a 0 to 1 measure combining precision and recall; higher means better agreement with the truth set.
- Structural variants are large DNA changes (deletions, duplications, rearrangements) typically over 50 letters.
- Phasing assigns variants to the parental chromosome copy they came from; phase block N50 measures how long these assigned stretches are.
- Sequencing depth is the average number of times each DNA position is read; higher depth usually improves detection but with diminishing returns.
- Read-level accuracy is how often individual reads match the true sequence. · level: research-level

<details><summary>Original abstract</summary>

Background How CycloneSEQ compares with established long-read sequencing platforms across variant classes and sequencing depths remains poorly characterized. Using the human reference sample HG002, we benchmarked CycloneSEQ against Oxford Nanopore Technologies (ONT) and Pacific Bioscience (PacBio) HiFi across read characteristics, genome alignment, variant detection, and haplotype phasing. Results The three platforms showed broadly similar genome coverage and performance in detecting single-nucleotide variants. At 30x, median F1 scores for structural variant detection in the Challenging Medically Relevant Genes benchmark were 0.838 for CycloneSEQ, 0.840 for ONT, and 0.835 for HiFi. In the refined whole-genome analysis, ONT achieved the highest structural variant F1 scores and also produced the longest reads overall. HiFi had the highest read-level accuracy and performed best in detecting small insertions and deletions. With LongPhase, raw phase-block N50 was highest for CycloneSEQ (2.124 Mb), followed by ONT (1.335 Mb) and HiFi (0.535 Mb), whereas HiFi achieved the highest phasing accuracy. Gains from additional sequencing depth began to diminish at intermediate depths, and depth requirements varied by variant class. Parameter tuning yielded modest improvements that varied among callers. Conclusions On HG002, CycloneSEQ generated long phase blocks and detected structural variants in challenging genes with F1 scores close to those of established platforms. Our reusable benchmarking framework can guide platform and sequencing depth selection for specific variant detection and phasing tasks.

</details>

## Cell and molecular biology

### [Mapping Stem Cell Extracellular Vesicle Recipients Reveals Age-Dependent Retargeting](https://www.biorxiv.org/content/10.64898/2026.12.10.772984v1)
*Thomas, N. T.; Saliu, T. P.; Walton, B. J. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.10.772984 v1 · relevance 0.20

- **In one sentence**: A computational framework that corrects for how many cells of each type are present maps which recipient cells in vivo take up muscle stem cell extracellular vesicles, and reports that in aged muscle the targeting shifts toward monocytes and macrophages rather than EV production dropping.
- **In plain words**: Stem cells release tiny packets called extracellular vesicles that carry signals to nearby cells. This paper asks whether aging weakens muscle repair because stem cells make fewer of these packets, or because the packets end up going to the wrong cells. The authors built a method to map which cells receive the packets in muscle, and they report that aged muscle still makes plenty of packets but sends them preferentially to immune cells such as monocytes and macrophages.
- **Why it matters**: It suggests that aging may disrupt where cell-to-cell signals go, not only how much is produced, which would reframe how stem cell decline is studied. The text does not show whether correcting this targeting would restore muscle function, so that link remains untested here.
- **Background needed**: - Stem cells: cells that can renew themselves and produce specialized cells for tissue repair.
- Extracellular vesicles (EVs): small membrane-bound packets released by cells that carry proteins, RNA and other molecules to other cells.
- Recipient cells: the cells that take up or receive EV contents.
- Single-cell atlas: a map that profiles individual cells, showing their types and states.
- Macrophages and monocytes: immune cells that engulf debris and pathogens (phagocytosis) and drive inflammation.
- Mechanically overloaded (MOV) muscle: a mouse model where muscle is made to work harder, mimicking the effects of exercise.
- The text is an abstract only; methods details and the size of effects are not given. · level: research-level

<details><summary>Original abstract</summary>

Aged stem cells show impaired tissue maintenance, potentially reflecting disruptions in the intercellular communication that coordinates tissue homeostasis. Extracellular vesicles (EVs) are important mediators of this communication, carrying molecular signals from stem cells to surrounding recipient cells to influence tissue function. However, whether age-related changes in EV communication arise from reduced EV production or altered delivery to recipient cell populations remains unclear. We developed a computational framework that distinguishes genuine EV targeting preferences by accounting for cell abundance, generating a single-cell atlas of stem cell EV recipients in vivo. Applying this to muscle stem cells, we reveal that aged tissue maintains EV production while recipient targeting becomes corrupted. Monocytes and macrophages become the dominant EV recipients in aged muscle, and recipients in aged exercise-mimicking mechanically overloaded (MOV) muscle are enriched for phagocytic and inflammatory programs. MOV partially corrects mistargeting in select populations. These findings reframe stem cell aging from reduced EV production to corrupted targeting and provide a quantitative approach for mapping EV communication across stem cell systems.

</details>

### [CD82 assembles a cell polarity protein complex that enhances myofiber repair and protects dystrophic muscle from damage](https://www.biorxiv.org/content/10.64898/2026.12.10.772909v1)
*Zhu, K.; Voshall, A.; Zhao, V. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.10.772909 v1 · relevance 0.16

- **In one sentence**: In mouse and human muscle stem cells, the tetraspanin CD82 forms a polarized complex with dystrophin, PTPN4, p38-gamma and the polarity protein PARD3, and overexpressing CD82 in dystrophic mdx5cv mouse stem cells improved differentiation, myofiber repair and muscle pathology.
- **In plain words**: Duchenne muscular dystrophy is a severe inherited disease in which muscles progressively weaken and break down because they lack a working dystrophin protein. This paper looks at a protein called CD82 that helps muscle stem cells mature into new muscle fibers and that works together with a set of signaling and polarity proteins. The authors found that boosting CD82 in the muscle stem cells of mice with a dystrophin defect helped them form muscle fibers, made muscles more resistant to contraction-induced injury, and improved muscle damage, without restoring dystrophin itself.
- **Why it matters**: The work suggests a possible route to improve muscle repair in Duchenne that does not depend on replacing dystrophin, which is a major goal of the field. The text does not show whether this approach would work in patients, and the evidence comes from mouse experiments plus human cell comparisons, so its clinical relevance remains to be tested.
- **Background needed**: - Duchenne muscular dystrophy (DMD) is caused by mutations in the dystrophin gene, which makes a protein that helps hold muscle fibers together.
- Muscle stem cells (satellite cells) repair muscle by dividing and fusing into new fibers.
- Cell polarity means a cell has distinct front and back or top and bottom sides; asymmetric division splits a cell into two daughters with different fates, one of which commits to becoming muscle.
- Tetraspanins are membrane proteins that organize other proteins into clusters on the cell surface; CD82 is one of them.
- PARD3 is a polarity protein; PTPN4 is a phosphatase (an enzyme that removes chemical tags) and p38-gamma is a kinase (an enzyme that adds them).
- The mdx5cv mouse is a model of dystrophin deficiency used to study the disease.
- Contraction-induced injury is a test in which muscles are damaged by repeated forced contractions. · level: research-level

<details><summary>Original abstract</summary>

Duchenne muscular dystrophy (DMD) originates from mutations in the dystrophin gene. The dystrophin protein is known to stabilize mature muscle fibers, but in muscle stem cells it has been associated with polarity establishment, a process which is severely affected in dystrophic muscle. Here we identify a previously unrecognized protein complex, including the tetraspanin CD82, that enhances dystrophic progenitor differentiation and myofiber stability in vivo. In unaffected mouse and human muscle stem cells, CD82 binds dystrophin, the phosphatase PTPN4 and the kinase p38 {gamma} through polarized interactions, which are all altered in human DMD progenitors. CD82 also binds the polarity protein PARD3, which segregates with committed progenitors during asymmetric muscle stem cell division and are conducive with enhancing muscle repair. Binding of CD82 with PARD3 is unaltered in human DMD muscle cells. Overexpression of CD82 in dystrophic muscle stem cells in vivo enhances myogenic differentiation and fusion into myofibers, increases resistance to contraction-induced injury, and improves muscle pathology in mdx5cv mice. These findings support CD82 as a potential therapeutic target for improving muscle regeneration in DMD, independent of dystrophin replacement.

</details>

## Immunology and microbiology

### [Ligation of Wall Teichoic Acids into the Staphylococcus aureus cell envelope, and the role of TcaA.](https://www.biorxiv.org/content/10.64898/2026.12.09.772542v1)
*Fenn, S.; Palk, N.; Massey, R. C.* · `microbiology` · bioRxiv doi:10.64898/2026.12.09.772542 v1 · relevance 0.10

- **In one sentence**: The paper shows that the Staphylococcus aureus protein TcaA attaches wall teichoic acids to peptidoglycan through a pathway independent of the LCP enzyme family, and that TcaA has a magnesium-dependent pyrophosphatase activity needed for this step.
- **In plain words**: Bacteria such as Staphylococcus aureus build a tough outer wall made of a mesh-like sugar-and-peptide layer (peptidoglycan) with long sugar-phosphate chains (wall teichoic acids) hooked onto it. This study looks at how those chains get attached, and finds that a protein called TcaA helps do this even when the known attachment enzymes are missing. The authors also report that TcaA can break apart a phosphate-containing molecule, and that changing a few of its amino acids weakens both this activity and the attachment.
- **Why it matters**: Staphylococcus aureus is a common cause of serious infections, and its wall helps it resist antibiotics and the immune system. The authors suggest TcaA could be a narrow-spectrum drug target, but the text does not test this, so that remains a possibility rather than a demonstrated result.
- **Background needed**: - Staphylococcus aureus: a bacterium that causes skin, bloodstream and other infections, some of them antibiotic-resistant.
- Cell envelope: the layered wall around a bacterial cell that protects it and gives it shape.
- Peptidoglycan: a mesh-like polymer of sugars and short peptides forming the core of the bacterial wall.
- Wall teichoic acids (WTA): chains of sugar and phosphate molecules attached to the wall that help with structure, resistance and virulence.
- LCP enzymes: a family of enzymes (LytR-CpsA-Psr) thought to attach WTA to peptidoglycan.
- Pyrophosphatase: an enzyme that splits a pyrophosphate (two linked phosphates) into separate pieces; it often needs magnesium to work.
- Mutagenesis: deliberately changing specific amino acids to test which ones matter for a protein's function.
- Narrow-spectrum target: a drug target found in a limited range of bacteria, so the drug would affect few other microbes. · level: research-level

<details><summary>Original abstract</summary>

Staphylococcus aureus relies on a complex cell envelope containing peptidoglycan (PG) and wall teichoic acids (WTA) that are essential for structural integrity, antimicrobial resistance, and virulence. While WTA ligation to PG is traditionally attributed to the LytR-CpsA-Psr (LCP) enzyme family, loss of the TcaA protein also reduces WTA incorporation through an unknown mechanism, impairing pathogenicity. Here, we show that TcaA promotes WTA ligation independently of LCP enzymes. Protein interaction and binding assays demonstrate that TcaA binds both PG and WTA and associates with late-stage WTA/PG biosynthetic machinery, including Tar enzymes, LCPs, and penicillin-binding proteins. Structural modelling and mutagenesis identified a magnesium-binding pocket (Asn104, Asp107, Glu110, Phe216) required for function. Recombinant TcaA displays magnesium-dependent pyrophosphatase activity that is markedly reduced by mutations in this pocket. Importantly, although an lcpABC triple mutant retains residual envelope WTA, deletion of tcaA in an LCP-null background completely abolishes WTA ligation and intensifies cell-wall stress responses. These findings identify TcaA as an LCP-independent pyrophosphatase required for WTA ligation and a potential narrow-spectrum antimicrobial target.

</details>

### [The nuclear speckle scaffold SRRM2 controls STAT2 splicing and innate immune gene expression during viral infection](https://www.biorxiv.org/content/10.64898/2026.12.08.772343v1)
*Tokamov, S. A.; Sarkar, R.; Jeltema, D. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.08.772343 v1 · relevance 0.10

- **In one sentence**: Depleting the nuclear speckle scaffold protein SRRM2 in interferon-treated or KSHV-infected cells reduces interferon-stimulated gene expression and boosts viral replication, via increased retention of the STAT2 terminal intron that yields a dominant-negative STAT2 and downregulation of the ISG15 E1 enzyme UBA7.
- **In plain words**: Cells contain small, non-membrane compartments in their nucleus called nuclear speckles, which help control how genes are read and edited into messages. This paper looks at what happens to the immune response when a core speckle protein, SRRM2, is rapidly removed during interferon signalling and during infection by Kaposi's sarcoma-associated herpesvirus. The authors report that losing SRRM2 weakens the antiviral gene program and lets the virus replicate more, because a key immune signalling gene, STAT2, is spliced incorrectly into a shortened, blocking form.
- **Why it matters**: It links a structural feature of the cell nucleus to antiviral defence through a specific RNA-processing step (STAT2 splicing), suggesting splicing is a point of immune control. The abstract alone does not show how broadly this applies beyond the cell systems and virus studied, so the wider significance is still to be tested.
- **Background needed**: - Interferons are signalling proteins cells release or respond to during viral attack; they switch on interferon-stimulated genes (ISGs) that fight infection.
- STAT2 is a signalling protein needed to turn on many ISGs.
- Splicing: when a gene is copied into RNA, unwanted intron segments are cut out and the remaining pieces joined; retaining an intron can produce a faulty protein.
- A dominant-negative variant is a faulty protein that interferes with the normal version.
- Nuclear speckles are membraneless blobs inside the nucleus that hold splicing factors; SRRM2 is a core scaffold component.
- ISG15 is an antiviral small protein attached to other proteins; UBA7 is the enzyme that starts this attachment.
- KSHV is a herpesvirus linked to Kaposi's sarcoma.
- A degron tag lets researchers make a protein disappear quickly on demand. · level: research-level

<details><summary>Original abstract</summary>

Nuclear speckles are dynamic membraneless organelles that integrate multiple gene regulatory activities. During infection, they undergo dramatic remodeling and localize near viral replication compartments. Here, we investigated their role in the innate immune response by fusing a degron tag to SRRM2, a core nuclear speckle scaffold protein, at its endogenous locus to enable rapid depletion. Loss of SRRM2 during interferon treatment or lytic Kaposi's sarcoma-associated herpesvirus (KSHV) infection significantly downregulated interferon-stimulated genes (ISGs) and enhanced viral replication. This resulted from increased retention of the terminal intron in STAT2, generating a truncated, dominant-negative STAT2 variant. One of the most strongly downregulated ISGs was UBA7, the E1 enzyme required for ISG15 conjugation to substrate proteins as part of the antiviral response, which played a prominent role in restricting KSHV virion production. These findings link nuclear speckles to innate immunity and highlight STAT2 splicing as a critical point of immune control.

</details>

## Cancer biology

### [Transcriptional and epigenomic landscape of a CSC-enriched paclitaxel-resistant ER+ breast cancer cell line](https://www.biorxiv.org/content/10.64898/2026.12.10.772971v1)
*Truong, T. H.; Anderson, R.; Trousdell, M. C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.10.772971 v1 · relevance 0.06

- **In one sentence**: In a paclitaxel-resistant, cancer-stem-cell-enriched ER+ breast cancer cell line, the study maps how coregulators PELP1 and SRC-3 co-occupy chromatin with ER, and how PR and STAT3 signaling appear to support tumorsphere formation.
- **In plain words**: Breast cancers that respond to hormones often stop responding to chemotherapy, and a small group of cancer stem-like cells is thought to drive this. The researchers grew a chemotherapy-resistant version of a common breast cancer cell line, then used gene activity, chromatin accessibility and protein-binding maps to see which control switches are active. They found that two helper proteins, PELP1 and SRC-3, sit together at certain gene regions, while progesterone receptor and STAT3 signaling appear to follow a separate pattern that supports stem-like cell growth.
- **Why it matters**: Understanding which signaling pathways keep stem-like cancer cells alive after chemotherapy may point to new drug targets for preventing relapse and spread. The text reports mouse and clinical-dataset links, but these are preliminary, and the work is in a single cell line, so its relevance to patients is not yet established.
- **Background needed**: - ER+ breast cancer: tumors that grow in response to the hormone estrogen; ER is the estrogen receptor.
- Progesterone receptor (PR) and STAT3/STAT1/STAT5: related signaling proteins that can switch genes on.
- Coregulators (PELP1, SRC-3): helper proteins that work with hormone receptors to control gene activity.
- Paclitaxel: a chemotherapy drug that stops cells dividing; resistance means cells survive it.
- Cancer stem-like cells (CSCs): a small subset of tumor cells thought to seed relapse and metastasis.
- Tumorsphere assay: growing cells in suspension to see how many stem-like clusters form, a proxy for stem-like activity.
- RNA-seq, ATAC-seq, CUT&RUN: methods that measure gene activity, open chromatin regions, and where specific proteins bind DNA.
- Xenograft / MIND model: human cancer cells implanted into mice to study growth and spread. · level: research-level

<details><summary>Original abstract</summary>

Background: Therapy resistance is a major clinical challenge in estrogen receptor-positive (ER+) breast cancer. Nuclear receptor (NR) coregulators PELP1 and SRC-3 exhibit nuclear and cytoplasmic functions that promote endocrine/chemotherapy resistance and breast cancer stem-like cell (CSC) phenotypes. We previously demonstrated that PELP1/SRC-3 cytoplasmic and nuclear complexes are enriched in therapy-resistant ER+ breast cancer. Here, we investigate how PELP1, SRC-3, ER, and progesterone receptor (PR) signaling cooperate to drive paclitaxel resistance (TaxR). Methods: We utilized a TaxR MCF7 model enriched for CSCs. The mouse mammary intraductal (MIND) model was used to assess tumor growth and metastasis. We integrated RNA-seq, ATAC-seq, and CUT&RUN (targeting PELP1, SRC-3, ER, and PR) to characterize the epigenomic landscape. Phenotypic validation was performed using tumorsphere assays and siRNA-mediated knockdown. Results: In vivo studies showed that TaxR MIND xenografts do not increase primary tumor burden, but do exhibit increased circulating tumor cells, indicative of higher metastatic potential. RNA-seq of TaxR CSC-enriched tumorspheres revealed upregulation of genes associated with paclitaxel resistance (e.g., ABC transporters, tubulins, Hippo signaling). Based on these genes, we identified a 20-gene signature associated with decreased recurrence-free and overall survival in clinical datasets using KM Plotter. Comparison with cytoplasmic PELP1 models identified 114 overlapping genes linked to NR signaling, inflammatory response, and epithelial-mesenchymal transition. CUT&RUN profiling identified enriched chromatin co-occupancy between PELP1 and SRC-3 in TaxR cells at selective regulatory regions. In contrast, mapping of PR occupancy defined a unique and non-overlapping genomic landscape, independent of PELP1/SRC-3, and enriched in a putative STAT1/3/5 DNA motif, suggesting an alternative transcriptional program linked to CSCs. RPPA and mass cytometry analysis confirmed upregulation of PR and STAT3 proteins in TaxR cells. Functional assays showed that both PR and STAT3 knockdown significantly inhibited tumorsphere formation, confirming their role in maintaining the CSC population. Conclusions: Our findings suggest that PELP1 and SRC-3, in coordination with reprogrammed PR and STAT3 signaling, drive the epigenetic landscape of therapy-resistant ER+ breast cancer. This study identifies a critical coregulator axis promoting CSC expansion. Targeting these vulnerabilities offers a potential strategy to overcome therapy resistance and prevent metastasis.

</details>

### [Oncogenic KRAS Promotes Desmoplastic and Immune Suppressive Remodeling Through CD73-Adenosine Signaling in Intrahepatic Cholangiocarcinoma](https://www.biorxiv.org/content/10.64898/2026.12.07.771986v1)
*Turabi, K.; Singh, K.; Caffrey, T. C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.07.771986 v1 · relevance 0.04

- **In one sentence**: In a mouse model of intrahepatic cholangiocarcinoma (a bile-duct liver cancer), oncogenic KRAS was linked to higher CD73 and A2B adenosine receptor expression, and CD73 blockade reduced tumor cells, fibroblast activation, collagen and immunosuppressive myeloid features.
- **In plain words**: This study looks at a liver bile-duct cancer that is hard to treat and is surrounded by dense scar-like tissue and immune cells that fail to fight it. The researchers built a mouse model in which a cancer-driving gene (KRAS) could be switched on to different degrees, and they found that stronger KRAS activity went with more of a molecule called CD73 and more tumor-supporting changes. Blocking CD73, which makes the signaling molecule adenosine, reduced tumor cells, scar-forming fibroblasts, collagen and immune-suppressing features in the models.
- **Why it matters**: It suggests a specific signaling route, CD73 to adenosine to the A2B receptor, as a possible drug target in a cancer with few treatment options. The text reports laboratory and mouse results only, so whether this helps patients is not shown here.
- **Background needed**: - Cholangiocarcinoma: cancer of the bile ducts inside the liver; often dense with fibrous scar-like tissue (desmoplasia).
- KRAS: a gene that normally relays growth signals in cells; mutated, "oncogenic" versions keep signals stuck on and drive cancer. G12V is one such mutation.
- Tumor microenvironment: the surrounding cells (fibroblasts, immune cells) and tissue that can help or hinder a tumor.
- CD73 (encoded by NT5E): an enzyme that converts molecules into adenosine, which can dampen immune responses and promote scarring.
- A2B receptor (ADORA2B): a cell-surface receptor that adenosine binds to, triggering downstream effects.
- Mouse model: lab animals engineered to develop the cancer so that treatments can be tested before human trials. · level: research-level

<details><summary>Original abstract</summary>

Background & Aims. Intrahepatic cholangiocarcinoma (iCCA) is an aggressive malignancy characterized by extensive desmoplasia and immune dysfunction, with limited effective therapeutic options. CD73-generated extracellular adenosine is a key regulator of tumor-promoting stromal and immune states, yet whether oncogenic KRAS engages this pathway to remodel the iCCA tumor microenvironment remains unknown. Approach & Results. We developed a lineage-restricted, inducible KrasG12V murine model of cholangiocyte-derived iCCA and integrated in vivo pharmacologic intervention and histopathologic analysis with in vitro transcriptomic, metabolomic, fibroblast, and macrophage analyses to define KRAS-driven tumor microenvironment interactions. Graded KrasG12V activation produced progressively aggressive iCCA with reduced survival, pERKT202/T185 activation, expansion of SOX9+ malignant cells, and marked upregulation of CD73, while RAS inhibition reduced NT5E expression, which encodes CD73, and ADORA2B, which encodes the A2B adenosine receptor. CD73 inhibition reduced SOX9-positive tumor cells, fibroblast activation, collagen deposition, and immunosuppressive myeloid features. Conditioned media from CD73-inhibited iCCA cells altered TGF{beta} and extracellular matrix-associated transcriptional programs in fibroblasts. Adenosine supplementation restored FAP and TGF{beta}1 expression, whereas A2B receptor blockade suppressed these responses, along with metabolomic evidence of reduced extracellular adenosine in the secretome of the iCCA cells following CD73 inhibition. Conclusions. These findings establish a graded KrasG12V model of cholangiocyte-derived iCCA and identify CD73-derived adenosine as a mediator of oncogenic KRAS-associated stromal and immune remodeling, highlighting the CD73-adenosine-A2B axis as a potential therapeutic target for disrupting the tumor-supportive microenvironment.

</details>

## Ecology and evolution

### [Incorporating structural information into models of protein evolution](https://www.biorxiv.org/content/10.64898/2026.12.08.772403v1)
*Seo, T.-K.; Thorne, J. L.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.08.772403 v1 · relevance 0.09

- **In one sentence**: The paper proposes a 400-state continuous-time Markov model that jointly tracks amino acid identity and a structural state at each protein position, and relates it to existing 20-state amino acid and 20-state structural models.
- **In plain words**: Scientists use mathematical models of how protein sequences change over evolutionary time to reconstruct family trees of species. This paper builds a model that looks at each position in a protein using two things at once: which amino acid is there, and what structural role that position plays in the folded protein. The authors show, through theory and analysis of real data, how standard amino-acid-only models and newer structure-only models fit inside this combined framework.</plain>
<parameter name="why">Better models of protein change can improve phylogenetic inference, which underpins much of evolutionary biology. The text does not report how much the combined model improves on existing methods, so its practical impact is unclear from this summary alone.
- **Background needed**: - Phylogenetics: reconstructing evolutionary trees from sequence data.
- Amino acids: the 20 building blocks of proteins; a protein is a chain of them.
- Protein tertiary structure: the three-dimensional folded shape of a protein.
- Continuous-time Markov process: a model where a character changes between states at random times with specified rates, used to describe substitution over time.
- State space: the set of possible values a position can take; here 20 x 20 = 400 combinations of amino acid and structural state.
- Substitution model: rules giving the rate at which one amino acid (or state) is replaced by another. · level: research-level

<details><summary>Original abstract</summary>

Probabilistic models of molecular sequence change have long played important roles in phylogenetic analysis. Recently, probabilistic models that incorporate information from protein tertiary structure but that do not directly represent amino acid sequence data have shown promise for phylogenetic inference. Here, we suggest new models of protein change in which structural information is combined with amino acid sequence information. By combining 20 amino acid states and 20 structural states, we represent each position in a protein sequence with one of 400 ($20^2$) possible character states and model the changes between these 400 states via a continuous-time Markov process. Through theoretical investigation and empirical data analysis, we show how conventional 20-state amino acid models and recently proposed 20 state structural models can be related within a 400-state framework.

</details>

### [Phylogenies capture functional diversity when branch lengths measure phenotypic change](https://www.biorxiv.org/content/10.64898/2026.12.08.772359v1)
*Maitner, B. S.; Pearse, W. D.; Roehrdanz, P. R. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.08.772359 v1 · relevance 0.09

- **In one sentence**: The paper argues that phylogenetic trees rescaled so branch lengths reflect inferred phenotypic change, rather than elapsed time, capture functional diversity better than dated trees and can change conservation priorities.
- **In plain words**: Researchers often use family trees of species to guess how different species are in traits they have not measured, and this is used to decide which species to protect. This paper asks whether those trees work better if the length of each branch reflects how much the traits have changed, instead of how many years have passed. The authors report that, across the varying rates of change seen in real groups of organisms, the trait-scaled trees describe functional differences better than standard dated trees, and in some cases better than the measured traits themselves.
- **Why it matters**: The result bears on a long-running debate about whether evolutionary trees can stand in for missing trait data, which matters for conservation ranking. The text does not show how broadly the findings hold beyond the clades analysed, so the strength of the claim is best judged after checking the full methods.
- **Background needed**: - Phylogeny: a branching diagram showing how species are related through shared ancestors.
- Branch length: in a dated tree, usually time since divergence; here, the paper proposes measuring it as inferred change in traits.
- Phylogenetic diversity: a measure of how much evolutionary history a set of species represents, used to set conservation priorities.
- Functional diversity: how much species differ in traits that affect how they live and what they do in ecosystems.
- Rate variation: traits and lineages evolve at different speeds, so time alone is a weak proxy for difference.
- Trait coverage: the share of species for which traits have actually been measured; sparse coverage limits direct comparisons. · level: research-level

<details><summary>Original abstract</summary>

Phylogenies are central to modern conservation biology, yet whether a phylogeny can stand in for unmeasured traits has been argued, without resolution, since phylogenetic diversity was proposed as a conservation currency. That debate has analysed phylogenetic data from the perspective of its topology (shared ancestry), largely disregarding branch lengths, which encode how much difference that ancestry implies. Time is a poor currency for phenotypic difference, because distance is not linear in time even at constant rates. Rates also vary among traits and branches. Measuring branches in inferred phenotypic change leaves the topology untouched, so any difference in performance belongs to the units alone. Here, we show that the shortcoming long attributed to phylogeny belongs to its branch lengths: rescaled trees describe functional difference better than dated trees throughout the rate variation real clades show, better than the measured traits themselves wherever trait coverage is sparse, and they change which species conservation would prioritize.

</details>

## Plant biology

### [The Conversation: Bidirectional Signaling Between Plants and Microbes under Environmental Stress](https://www.biorxiv.org/content/10.64898/2026.12.09.772645v1)
*Hamek, L.; Perche, T.; Peralta, J. M. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772645 v1 · relevance 0.13

- **In one sentence**: A review of signaling between plants and their associated microbes under environmental stress, covering calcium, redox, and microbiome recruitment, plus a reanalysis of four public transcriptomic datasets.
- **In plain words**: This paper is a review of how plants and the microbes living on or in them send each other chemical messages, especially when conditions are harsh. The authors describe how plant signals affect microbial movement, sticking to surfaces, and biofilm formation, and how microbes in turn affect plant growth and defenses. They also reanalyzed four existing gene-activity datasets and report candidate processes that may be involved, though the abstract does not give specific results.
- **Why it matters**: Plant-microbe communication affects crop resilience to stress, so the framing may matter for agriculture. The abstract only points to candidate processes and proposes future experiments, so its practical impact is not yet established.
- **Background needed**: - Transcriptomics: measuring which genes a cell or tissue switches on or off, often across conditions.
- Microbiome: the community of microbes living in or on a host, such as roots.
- Calcium and redox signaling: plants use rapid changes in calcium levels and in reactive chemical states as internal messages.
- Chemotaxis and biofilms: microbes move toward or away from chemicals, and some stick together into protective films on surfaces.
- Biosensors and live imaging: tools that light up when a signal is present, letting researchers watch signaling in real time.
- Reanalysis: running new analysis on data someone else already collected; it generates hypotheses rather than proving causes. · level: research-level

<details><summary>Original abstract</summary>

Plants and associated microorganisms exchange signals that regulate colonization, immunity, nutrient acquisition, and adaptation to environmental stress. These interactions involve interconnected metabolic, hormonal, electrical, nutritional, redox and ionic regulatory pathways that depend on environmental conditions and the physiological states of both partners. Here, we review how plant-derived cues influence microbial sensing and behavioral transitions including chemotaxis, motility, attachment, and biofilm formation, and how microorganisms reciprocally modulate plant development and defense. Particular emphasis is placed on calcium-associated signaling, redox regulation, and stress-dependent microbiome recruitment. We independently reanalyze four publicly available transcriptomic datasets to investigate context-specific responses associated with plant-microbe interactions and environmental stress. These analyses reveal context-dependent changes in nutrient metabolism, stress responses, microbial motility, and plant immunity, highlighting candidate processes potentially involved in bidirectional signaling. We discuss how integrating comparative transcriptomics with genetically encoded biosensors, live imaging, and controlled perturbations could distinguish reciprocal signaling from parallel adaptive responses. Together, these approaches provide a framework for understanding and engineering resilient plant-microbiome interactions.

</details>

### [Lead (Pb) exposure causes root epidermal-specific twisting associated with microtubule orientation](https://www.biorxiv.org/content/10.64898/2026.12.08.772382v1)
*Zheku, J.; Mello, S.; Hazelwood, O. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.08.772382 v1 · relevance 0.06

- **In one sentence**: Reports that Arabidopsis and maize roots twist right-handedly under lead (Pb) exposure, a twisting confined to epidermal cell layers and linked to angled orientation of cortical microtubules and cellulose microfibrils in Arabidopsis epidermis.
- **In plain words**: Plant roots grow through soil that can contain toxic metals such as lead. This study found that roots of a model plant (Arabidopsis) and a crop (maize) coil in a right-handed twist when lead is present, and that the twisting comes from the outer skin layer of the root rather than the inner tissues. The authors also observed that the internal fibres that guide cell wall growth, and the cellulose strands in the wall, are arranged at an angle in that outer layer.
- **Why it matters**: It is a first report, as described in the text, of a root-level adaptive response to a toxic metal, and it links changes at the scale of cell skeleton, cell and whole organ. The text does not show whether the twisting helps the plant survive lead, so its functional significance remains unclear.
- **Background needed**: - Roots absorb water and nutrients from soil and can also take up toxic metals like lead.
- Microtubules are protein filaments inside plant cells that guide the direction in which cell walls are laid down and cells expand.
- Cellulose microfibrils are strands of cell-wall material; their angle controls how a cell grows, so changing angles can make an organ twist or coil.
- The epidermis is the outermost cell layer of the root; the inner layers are tissues beneath it.
- "Right-handed twist" describes a helical coil, like a standard screw thread, seen along the root.
- Arabidopsis thaliana is a small model plant widely used in lab research; Zea mays is maize. · level: intermediate

<details><summary>Original abstract</summary>

Plants are continuously exposed to changing environments, which must be interpreted and integrated into plant responses. Plant roots, which function to absorb water and nutrients from the soil, are also exposed to toxic metals along with essential minerals. To date, the roots adaptive response to toxic metal has not been reported, although the roots are exposed to distinct toxic metals for a wide range of concentrations throughout plant evolution. In this study, we demonstrated that the model plant Arabidopsis thaliana and the crop plant Zea mays roots twist towards the right-handed direction in presence of toxic metal, lead (Pb), as an adaptive response. The right-handed root twisting is a cell-type specific response of root epidermal, not inner, layers in both species. Furthermore, the microtubule, as well as cellulose microfibril, orientation in the epidermis of Arabidopsis thaliana is angular. This study highlights the multi-scale (cytoskeleton to cell to tissue) twisting as an adaptive response to Pb.

</details>

## Bioengineering and synthetic biology

### [Calcium-activated protein secretion for controlled delivery with synthetic cells](https://www.biorxiv.org/content/10.64898/2026.12.10.773038v1)
*Chen, S. J.; Parvizian, P.; Huang, A. J. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.10.773038 v1 · relevance 0.06

- **In one sentence**: A synthetic-cell system in which calcium activates calpain-1 protease to cut protein or peptide cargo off a lipid membrane tether, letting a cell-penetrating peptide carry it across the membrane, demonstrated on SUPER templates and in synthetic cells with a calcium ionophore.
- **In plain words**: Researchers built artificial, non-living cell-like compartments that can release a stored protein when calcium is present. Calcium acts as a signal, and an enzyme that calcium switches on snips the protein free from the membrane it was attached to. The freed protein can then pass through the membrane and get out, and the authors showed this for a fluorescent protein and a small peptide.
- **Why it matters**: The work offers a possible way to connect sensors, such as calcium-gated channels, to a controlled release step, which could matter for future stimulus-responsive drug delivery. The text presents it as a tool for future integration, so its practical value for therapies is still unproven.
- **Background needed**: - Synthetic cells: man-made compartments built from lipids (fat-like molecules) that imitate living cells but are not alive.
- Lipid membrane: a thin double layer of fat molecules that forms the cell boundary.
- Calcium as a second messenger: a signal ion that living cells use to relay messages inside them.
- Calpain-1: a calcium-activated protease, an enzyme that cuts proteins.
- Penetratin: a cell-penetrating peptide that helps molecules cross membranes.
- His6-Ni-NTA and SNAP-tag: chemical tags used to temporarily attach the cargo to the membrane.
- Ionophore: a molecule that lets ions such as calcium cross a membrane.
- SUPER templates: supported lipid bilayers with extra membrane reservoir, used as a test platform.
- HiBiT and FLAG tags: short peptide labels used to detect or identify the released molecules. · level: research-level

<details><summary>Original abstract</summary>

Synthetic cells are nonliving structures that mimic biological cells and hold promise for stimuli-responsive drug delivery. A key design challenge is coupling different sensing systems to a robust release mechanism. Here, we introduce calcium-activated protein secretion (CAPS), a system that releases purified, preloaded protein and peptide cargo from synthetic cells via a calcium-activated protease. Inspired by calcium's role as a second messenger in living cells, we chose it as a trigger to link upstream sensing modules, such as gated ion channels or pores, to cargo release. Cargo fused to the cell-penetrating peptide penetratin is tethered to lipid membranes through His6-Ni-NTA or SNAP-tag-benzylguanine interactions. Calcium activates calpain-1, which cleaves the cargo from its membrane tether, allowing penetratin to mediate its passage across the synthetic cell membrane. We demonstrate calpain-mediated cleavage using supported lipid bilayers with excess membrane reservoir (SUPER) templates. In synthetic cells, calcium influx mediated by a calcium ionophore triggered redistribution of CAPS-mCherry from the membrane to the lumen. We further demonstrate extracellular release of a mCherry-FLAG-tag protein and HiBiT peptide. This platform provides a useful tool for future integration with sensing systems to develop synthetic cells for programmable, stimuli-responsive therapeutics.

</details>

### [RNA Hexamer Motifs Promote RNA-Binding Protein-Mediated Nuclear Shuttling of Oligonucleotide Therapeutics](https://www.biorxiv.org/content/10.64898/2026.12.09.772657v1)
*Chang, R.; Li, Y.; Fang, Y. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.09.772657 v1 · relevance 0.05

- **In one sentence**: The paper reports short RNA hexamer motifs that recruit endogenous nucleocytoplasmic shuttling RBPs (chiefly hnRNPA1 and hnRNPA2B1) to raise nuclear accumulation of antisense oligonucleotides and siRNAs, and tests this in vitro, in vivo, and in a Duchenne mouse model with a bottlebrush polymer delivery platform.
- **In plain words**: Many drugs made of synthetic RNA or DNA-like strands need to reach the cell nucleus to act on RNA there, but they get in poorly. The authors attached short RNA "address tags" that stick to proteins which naturally travel in and out of the nucleus, and found that one tag (R1) helped drugs accumulate in the nucleus. In a mouse model of Duchenne muscular dystrophy, combining this tag with a polymer delivery carrier increased a targeted exon-skipping effect about threefold across muscle tissues compared with the same drug without the tag.
- **Why it matters**: Nuclear delivery is a recognized bottleneck for oligonucleotide drugs, so a modular tag that uses natural RNA-protein transport could be useful if it generalizes beyond the cases tested. The text reports limited changes in gene expression and splicing, but the evidence comes from one model RBP, one disease model, and one delivery platform, so broader applicability is not yet shown.
- **Background needed**: - Antisense oligonucleotides (ASOs) and siRNAs are synthetic nucleic-acid drugs that bind RNA to change its processing or to degrade it.
- Many target RNAs act inside the cell nucleus, so drugs must cross the nuclear envelope to be effective.
- RNA-binding proteins (RBPs) bind specific RNA sequences and shuttle between nucleus and cytoplasm; hnRNPA1 and hnRNPA2B1 are examples.
- Exon skipping: an ASO blocks a splice site so a faulty exon is left out of the mature message; in Duchenne muscular dystrophy, skipping exon 53 can restore a partly functional dystrophin protein.
- A hexamer is a six-nucleotide RNA sequence; a bottlebrush polymer is a densely branched polymer used as a delivery carrier.
- Transcriptome-wide analysis measures gene expression and alternative splicing across the whole set of transcripts, to check for unintended effects. · level: research-level

<details><summary>Original abstract</summary>

Efficient nuclear delivery remains a key challenge for oligonucleotide therapeutics targeting nuclear RNA. Inspired by naturally occurring RNA localization mechanisms, we developed RNA hexamer motifs that recruit endogenous nucleocytoplasmic shuttling RNA-binding proteins (RBPs) to promote nuclear accumulation. Using hnRNPA1 as a model RBP, we identified a high-affinity RNA hexamer, R1, and generated chemically optimized derivatives. RBP profiling and functional perturbation studies implicated hnRNPA1 and hnRNPA2B1 in R1-mediated nuclear accumulation, while transcriptome-wide analyses revealed limited perturbations in gene expression and alternative splicing. Motif incorporation enhanced antisense oligonucleotide- and small interfering RNA-mediated modulation of nuclear RNA targets in vitro and in vivo. Integration of R1 with a bottlebrush polymer-assisted delivery platform increased exon 53 skipping approximately threefold across muscle tissues in a mouse model of Duchenne muscular dystrophy relative to the corresponding R1-free formulation. These findings establish RNA-based nuclear targeting as a modular delivery strategy, extending the sequence programmability of oligonucleotide therapeutics from molecular target recognition to subcellular localization.

</details>

## Mathematical biology (arXiv)

### [Unraveling the fractional SIS epidemic process](https://arxiv.org/abs/2612.18652)
*Brian L. Chang, Matteo D'Alessandro, Piet Van Mieghem* · `q-bio.PE` · arXiv:2612.18652v1 · relevance 0.10

- **In one sentence**: The paper studies the fractional-order (alpha) extension of a continuous-time Markov SIS epidemic model on small graphs, aiming to interpret what the extension physically means, using time-varying epidemic rates.
- **In plain words**: The paper asks what a "fractional" version of a standard disease-spread model actually means in the real world. The authors work with a simple model of infection spreading back and forth between people on small networks. They report that their results with rates that change over the course of an epidemic point toward a physical interpretation, but they say a complete understanding is not yet reached.
- **Why it matters**: Fractional extensions of random-process models have an attractive exact solution, but their real-world meaning has been unclear. The paper is a tentative step toward answering that, and the text itself says the interpretation is still incomplete, so it should be read as partial progress.
- **Background needed**: - SIS model: a standard epidemic model where people are either susceptible (S) or infected (I), and recover back to susceptible, with no lasting immunity.
- Continuous-time Markov process: a random process where changes happen at any moment, and the future depends only on the present state.
- Graph: a network of nodes (people) connected by edges (contacts).
- Fractional calculus: a generalization of derivatives and integrals to non-integer orders; the order alpha between 0 and 1 changes how memory or waiting behaves in the model.
- Mittag-Leffler function: a generalization of the exponential function that appears in the exact solutions of fractional models.
- Time-varying rate: an infection or recovery rate that changes during the epidemic rather than staying fixed. · level: research-level

<details><summary>Original abstract</summary>

Fractional calculus allows us to extend any continuous-time Markov process to a broader class in the fractional order $\alpha$, with a highly attractive exact solution, where the exponential eigenfunctions are replaced by Mittag-Leffler eigenfunctions. The mathematical elegance raises the question of the physical meaning of the $\alpha$-fractional extension. While confining to simple SIS epidemics on small graphs, we unravel here some of its underlying mechanisms. Although a complete and precise understanding is not yet achieved, our results on time-varying epidemic rates (that occur in real epidemics over its entire course) seem to point towards a physically correct interpretation of the $\alpha$-fractional extension of Markov processes.

</details>

### [Inferring cell-cell signaling interaction by integrating spatiotemporal dynamics of gene expression and cell morphology](https://arxiv.org/abs/2612.18157)
*Yixuan Chen, Hongli Wang, Guoye Guan* · `q-bio.QM` · arXiv:2612.18157v1 · relevance 0.09

- **In one sentence**: A data-driven framework combining single-cell gene expression, spatial proximity, and 3D cell morphology infers which cells signal to which during C. elegans embryo development, using Wnt signaling as the test case.
- **In plain words**: Cells in a developing embryo talk to each other by sending chemical messages that bind to receptors on neighboring cells, but it is hard to tell which cell is sending to which. This paper builds a computational method that combines gene activity data, how close cells sit to one another in 3D, and the shapes of the cells to predict likely sender-receiver pairs. Applied to Wnt signaling in a worm embryo, it proposes 126 candidate pairs involving 29 receiving cells.
- **Why it matters**: Mapping cell-to-cell signals in a whole developing animal is a hard, largely unsolved problem, so a method that generates testable predictions could guide lab experiments. The text does not show how well the predictions hold up beyond the supporting reporter and transcriptome data it cites, so its wider usefulness is still to be tested.
- **Background needed**: - Signaling: cells release ligand molecules that bind receptors on other cells, triggering responses.
- Wnt: a family of signaling proteins that guides development in many animals.
- C. elegans: a tiny roundworm whose embryo has a fully mapped cell lineage, so every cell can be tracked by name.
- Single-cell transcriptomics: measuring which genes are active in individual cells.
- Fluorescent reporters: genes tagged with glowing markers so their activity can be seen under a microscope.
- Lineage tracing: following which cells descend from which through divisions. · level: research-level

<details><summary>Original abstract</summary>

Intercellular signal transduction, where ligands bind to receptors to trigger cellular responses, is a crucial regulatory mechanism for a wide range of physiological processes. However, constrained by the molecular complexity and technological difficulties, it remains challenging to systematically resolve ligand-receptor cell pairs and link them to downstream physiological events. Here, we developed a data-driven computational framework integrating single-cell gene expression profiles, spatial constraints, and three-dimensional cell morphology to systematically infer cell-cell signaling events. Illustrated with Wnt signaling during Caenorhabditis elegans embryogenesis, 126 putative signaling pairs involving 29 candidate receptor cells are identified. Fluorescent reporter profiles covering 412 genes and a single-cell transcriptomic dataset covering over 20,000 genes provide complementary evidence of daughter-cell expression divergence. Candidate signaling pairs were associated with several developmental processes, including bilateral symmetry among embryonic progenitors of larval Wnt-responsive cells, apoptotic fate divergence with putative engulfment by sister or cousin cells, and successive signaling events during coelomocyte specification. By integrating molecular profiling, lineage tracing, and spatial morphodynamics, this framework not only provides testable targets for the experimental verification of signal sources, but also offers an extensive approach for systematically inferring signaling networks in other multicellular systems.

</details>

## Epidemiology

### [Vascular risk, small vessel disease and cognition: ethnoracial profiles in 14 cohorts](https://www.medrxiv.org/content/10.64898/2026.12.10.26369811v1)
*Husein, N. K.; Ho, M. P.; Lin, K. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.10.26369811 v1 · relevance 0.13

- **In one sentence**: A cross-sectional individual-participant analysis of 12,752 adults from 14 cohorts testing how vascular risk factors and cerebral small vessel disease markers relate to each other and to cognition, with comparisons across ethnoracial groups.
- **In plain words**: This study looks at how common heart-and-blood-vessel risks, such as high blood pressure and diabetes, relate to tiny damage in the brain's small blood vessels and to thinking skills. Researchers pooled data from 14 international groups of adults, covering about 12,750 people. They found that high blood pressure and diabetes were linked to more white matter damage (visible brain-scan changes), and that this damage was tied to slower processing, weaker memory and lower overall cognition.
- **Why it matters**: Small vessel disease is a known contributor to dementia and stroke, so knowing which risk factors track with which brain-scan markers helps frame prevention and assessment. The authors say that brain imaging complements but does not replace checking vascular risk in patients. The study is cross-sectional, so it shows associations at one point in time rather than cause and effect.
- **Background needed**: - Cerebral small vessel disease (CSVD): damage to the brain's smallest blood vessels, seen on MRI scans.
- White matter hyperintensities (WMH): bright spots on MRI showing damage to the brain's wiring tissue.
- Perivascular spaces (PVS): small fluid-filled channels around blood vessels, visible on MRI when enlarged.
- Lacunes: small fluid-filled cavities left by tiny strokes deep in the brain.
- Vascular risk factors: hypertension (high blood pressure), diabetes, body mass index, smoking, alcohol use.
- Cross-sectional: data collected at one point in time.
- Meta-analysis: statistically combining results from several separate studies.
- Ethnoracial groups: categories used in the study to describe participants' ethnic and racial background.
- Intracranial volume: a measure of overall head size, used to adjust brain measures. · level: research-level

<details><summary>Original abstract</summary>

INTRODUCTION: Cerebral small vessel disease (CSVD) contributes to dementia, stroke and cognitive decline. Whether vascular risk factors relate similarly to each CSVD neuroimaging marker, which markers relate to cognition, and whether these profiles differ across ethnoracial groups is under-explored. METHODS: Cross-sectional individual-participant-data analysis of 12,752 adults from 14 international cohorts. Within each cohort, white matter hyperintensities (WMH), perivascular spaces (PVS), lacunes and brain volumes were regressed on hypertension, diabetes, body mass index, smoking, alcohol, APOE {varepsilon}4 and education, and cognition on these MRI measures. Estimates were pooled by random-effects meta-analysis with false discovery rate correction. Cohort-, age- and sex-adjusted group profiles were compared without and with intracranial-volume adjustment. RESULTS: Hypertension ({beta}, 0.222 SD; 95% CI, 0.119-0.325) and diabetes ({beta}, 0.182 SD; 95% CI, 0.091-0.273) were associated with greater whole-brain WMH (7 cohorts each), as was each 10 mm Hg higher systolic or diastolic pressure (linear models). Diabetes was associated with lacune presence and count and, in secondary blood-pressure analyses, diastolic pressure with PVS counts. Greater WMH was related to lower processing speed, memory and global cognition, and more lacunes to lower global cognition and memory. Hypertension-WMH and diabetes-WMH associations were present within each main ethnoracial group and varied little by ethnoracial group or sex. Groups with more vascular risk did not have greater WMH. DISCUSSION: Vascular risk factors showed cross-sectional, marker-specific associations with CSVD. Ethnoracial differences in WMH partly attenuated with head-size adjustment, and ethnoracial group was largely confounded with cohort; WMH was available in 7 cohorts. Clinically, neuroimaging complements, but does not replace, vascular-risk assessment.

</details>

### [Sampling strategies for observational studies using big data: An empirical evaluation of COVID-19 vaccination research in the NHS England Secure Data Environment](https://www.medrxiv.org/content/10.64898/2026.12.11.26370238v1)
*Karthikeyan Suseeladevi, A.; Walker, V.; Ip, S. H. Y. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370238 v1 · relevance 0.04

- **In one sentence**: Evaluates how much random subsampling of non-outcome individuals in very large UK electronic health record datasets affects precision and hazard ratio estimates for COVID-19 vaccine safety outcomes (pulmonary embolism and portal vein thrombosis).
- **In plain words**: Large UK health records were collected during the COVID-19 pandemic, but analysing all of them can be too slow or too costly on ordinary computers. The authors tested whether keeping every person who had the rare side-effect event but only a small random share of everyone else gives similar answers about vaccine links to two blood clot conditions.
- **Why it matters**: Studies on very large health datasets face practical limits on computing power, so a sampling approach that keeps results reliable could make such research cheaper and more accessible. The paper's suggested rule of thumb, about ten or more people without the outcome for each person with it, is specific to this dataset and the models used, and its general applicability is not shown here.
- **Background needed**: - Hazard ratio (HR): a measure of how much faster or slower an event happens in one group compared with another over time; an HR near 1 means little difference.
- Confidence interval (CI): the range of values the true effect is plausibly within.
- Cox model: a standard statistical model for time-to-event data, here used to compare outcome rates after vaccination.
- Inverse probability weights: adjustments that correct for the fact that only a sample of people without the outcome was kept.
- Pulmonary embolism (PE) and portal vein thrombosis (PVT): blood clots in the lungs and in a vein of the liver, respectively; both are rare.
- ChAdOx1-S: the Oxford/AstraZeneca COVID-19 vaccine.
- Secure Data Environment: a protected NHS England platform for analysing linked health records. · level: intermediate

<details><summary>Original abstract</summary>

Background: Very large datasets derived from routinely collected electronic health records were made available in the UK during the pandemic for COVID-19 research. However, statistical analyses of such datasets may entail substantial computational costs or not be feasible in standard computing environments. Methods: We examined the impact of randomly sampling people who did not experience the outcome event on the precision of log hazard ratios (HRs) estimated using age-sex and maximally adjusted Cox models with inverse probability weights accounting for the sampling using published associations of COVID-19 vaccination with incidence of pulmonary embolism (PE) and portal vein thrombosis (PVT). We created datasets including all people with and 0.001%, 0.01%, 0.1%, 1%, 10%, 20% or 50% randomly sampled subsets of people without the outcome. We estimated the ratio of the between sample standard deviation (SD) for different sampling fractions versus 20% and calculated geometric mean (GM) HRs and 95% CIs. Results: Analyses included 38,744,170 (PE:6495; PVT:115) and 7,418,770 (PE:5650; PVT:45) people aged <70 and [&ge;] 70 years who received COVID-19 vaccines. Datasets ranged from 6,435 to 19,375,110 people. Between-sample SDs decreased with increasing sampling fraction and number of outcomes and were generally larger in maximally adjusted analyses. GM HRs and 95% CIs were close to those from the largest datasets (sampling fractions [&ge;]20%) when sampling fractions were [&ge;]1%. For example, the maximally adjusted GM HR (95% CI) for PE in weeks 1-4 after ChAdOx1-S was consistently 0.94 (0.85,1.05) for sampling fractions [&ge;]1% (N=393,430; ratio without:with PE=64). Conclusion: COVID-19 research often requires analysis of very large datasets. Outcome-based sampling produced HRs similar to those from the largest datasets analysed while substantially reducing dataset size and improving computational efficiency. Researchers should use sampling fractions that achieve ratios of people without:with the outcome [&ge;]10, with larger fractions for models including many covariates or rare outcomes.

</details>

## Infectious diseases

### [Gut profiles of asymptomatic Salmonella carriers suggest that microbiota composition may prevent disease](https://www.medrxiv.org/content/10.64898/2026.12.10.26370143v1)
*Chen, C.; Herzog, M.; Nguyen, B. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.10.26370143 v1 · relevance 0.04

- **In one sentence**: Small case-comparison study finding that asymptomatic Salmonella carriers and symptomatic patients have similarly reduced gut microbiota diversity, with symptomatic patients lacking Lachnospiraceae and Ruminococcaceae, while isolate virulence did not differ by disease status.
- **In plain words**: Salmonella is a common bacterium that causes stomach illness, but most people who carry it show no symptoms. This study compared the gut bacteria of people with and without symptoms, and tested whether the Salmonella strains themselves differed in how harmful they were. The strains looked similar in both groups, and the people with symptoms had fewer of certain gut bacteria families that are linked to gut health.
- **Why it matters**: It suggests the community of gut microbes, rather than the germ's genes, may influence whether an exposed person becomes ill, which could point toward protective strategies. The link is only an association in a small sample (9 symptomatic patients, 23 carriers), so it is a hypothesis for future study rather than evidence of protection.
- **Background needed**: - Salmonella: bacteria that commonly cause diarrhea and stomach cramps; most exposed people recover without carrying a visible illness.
- Asymptomatic carrier: someone who harbors the bacteria without feeling sick.
- Gut microbiota: the community of bacteria living in the intestine.
- 16S rRNA sequencing: a method that identifies bacteria by reading a shared gene segment, showing which groups are present and in what proportions.
- Alpha diversity: how many different kinds of bacteria are present in one sample.
- Enterotype: a cluster of gut communities with a similar overall makeup.
- Lachnospiraceae and Ruminococcaceae: bacterial families often associated with healthy gut function.
- Fecal microbiota transplant (FMT): moving stool from a donor to a recipient to reshape gut bacteria. · level: intermediate

<details><summary>Original abstract</summary>

Background: While most persons exposed to Salmonella develop gastroenteritis, less than 1% of the general population is asymptomatically colonized. To identify mechanisms protecting against symptomatic infection, we characterized the gut microbiota of asymptomatic Salmonella carriers, symptomatic patients and healthy controls. Methods: Fecal samples were collected from 9 symptomatic Salmonella patients, 23 asymptomatic carriers, 11 fecal microbiota transplant donors and 9 healthy individuals. Isolate virulence was assessed by genome analysis and mouse infection, and the microbiota was profiled by 16S rRNA amplicon sequencing with inferred functions. Results: No genomic feature of Salmonella isolates was associated with symptomatic infection. Mice infected with S. Typhimurium or Enteritidis strains from symptomatic and asymptomatic individuals showed comparable colonization and pathology. Symptomatic and asymptomatic carriers showed similar but markedly reduced alpha diversity compared to donors and healthy individuals. Multivariate analysis distinguished all groups except donors from healthy individuals, although significantly heterogeneous group dispersions may contribute to these differences. Symptomatic profiles showed reduced prevalence of Lachnospiraceae and Ruminococcaceae, and of predicted degradation and biosynthesis functions. Community profiling identified three enterotypes resembling eubiotic-like, dysbiotic-like and intermediary profiles, with the dysbiotic profile similarly depleted in these families. Discussion: The comparable virulence of symptomatic and asymptomatic isolates suggests that strain virulence does not determine whether the host develops disease. Symptomatic patients instead lacked Lachnospiraceae and Ruminococcaceae, families reported to be positively associated with gut health, while several beneficial species were enriched in non-symptomatic profiles. Future studies should investigate the protective potential of these taxa.

</details>

### [Leveraging Electronic Health Data to Map West Nile Neuroinvasive Disease Risk in Maryland and Washington DC](https://www.medrxiv.org/content/10.64898/2026.12.09.26369998v1)
*Judson, S.; Stephan, N.; Biche, P. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.09.26369998 v1 · relevance 0.03

- **In one sentence**: This paper uses granular electronic health records, fine-scale eco-epidemiological covariates, and ecological niche modeling to map West Nile neuroinvasive disease risk at 1 km² resolution in Maryland and Washington, DC, and compares three ways of correcting for healthcare surveillance bias.
- **In plain words**: West Nile virus is spread by mosquitoes and can cause a serious brain and nervous system illness. This study uses patient medical records from hospitals and clinics, along with local environmental data, to estimate which small neighborhoods in Maryland and Washington, DC are at higher risk for that severe illness. The authors also tested three ways to account for the fact that people who get tested or seen by doctors are not a random sample of everyone.
- **Why it matters**: Maps at the scale of a neighborhood could help health departments target mosquito control and prevention where they are most needed, rather than relying on county-wide estimates. The text does not report how well the maps perform against outcomes beyond saying the data predict spatial risk, so the practical value remains to be judged from the full paper.
- **Background needed**: - West Nile virus (WNV) is transmitted by mosquitoes, mainly among birds, and occasionally to people.
- Most infections cause no or mild symptoms; the neuroinvasive form (WNND) affects the brain, spinal cord or nerves and is severe.
- Electronic health records (EHR) are digital patient medical records; "granular" means they contain detailed, location-level information.
- Ecological niche modeling estimates where conditions suit a disease, using environmental variables such as climate, land cover or habitat.
- Surveillance bias: disease cases are only found where people are tested and reported, so maps can reflect healthcare access rather than true risk.
- 1 km² resolution means the map divides the area into squares about 1 km on each side. · level: research-level

<details><summary>Original abstract</summary>

West Nile virus (WNV) is a mosquito-transmitted virus that can cause West Nile neuroinvasive disease (WNND), a highly morbid condition. Identifying communities at greatest risk for WNND could support targeted interventions. While spatial predictions for WNND have been created, these are often at coarse spatial resolution and rarely at the level representing the human-animal-environmental interface. Using granular electronic health record (EHR) data, high-resolution eco-epidemiological covariates, and ecological niche modeling, we predict areas at increased risk for WNND in Maryland and Washington, DC at a 1 km2 resolution. We also compare the performance of three methods to adjust for healthcare surveillance bias. Our findings show that high-resolution EHR and eco-epidemiological data predict spatial risk for WNND, which could inform local preventive measures.

</details>

## Public and global health

### [Childhood Dental Caries and Oral Health Behaviors in a Conflict-Affected Setting: A Cross-Sectional Study Among Children Aged 5-7 Years in Damascus, Syria](https://www.medrxiv.org/content/10.64898/2026.12.10.26370194v1)
*Sulaiman, A. R.; Khalil, P. S.; Alrashee, D.* · `public and global health` · medRxiv doi:10.64898/2026.12.10.26370194 v1 · relevance 0.07

- **In one sentence**: A clinic-based cross-sectional study of 150 children aged 5-7 in Damascus, Syria, reporting high primary-tooth caries prevalence and associations with less frequent toothbrushing and older age, with parental education, diet, and behaviors examined as exposures.
- **In plain words**: This paper looks at tooth decay in young children in Damascus, a city living through conflict. The researchers asked parents about their education, brushing habits and diet, then examined the children's teeth from 150 children attending pediatric dental clinics. Nearly all the children had decay in their baby teeth, and children who brushed no more than once a day, and older children within the 5-7 age range, tended to have more decayed teeth.
- **Why it matters**: Tooth decay is common in children and can affect eating, sleep and well-being, so it may add to wider health gaps, especially in settings disrupted by war. The authors note the sample came from clinics rather than the general population and the design cannot show cause, so the results are best read as associations that suggest where caregiver-focused prevention could help.
- **Background needed**: - Dental caries: tooth decay caused by bacteria acting on sugars and starches in the mouth.
- Primary (baby) teeth vs permanent teeth: the study counts decay in baby teeth (dmft: decayed, missing, filled teeth) as its main measure, and permanent teeth (DMFT) separately.
- Cross-sectional study: a snapshot at one time point; it can show links but not what causes what.
- Nonprobability clinic sample: children were recruited from clinics, not randomly chosen from the population, so prevalence figures may not represent all children.
- Poisson regression with incidence rate ratios (IRR): a statistical model for count data; an IRR of 1.38 means about 38% higher count rate in that group, after adjusting for other factors.
- Confidence interval (CI): the range within which the true value likely falls. · level: intermediate

<details><summary>Original abstract</summary>

Background: Dental caries remains a major public health challenge affecting children worldwide and may contribute to broader health inequalities through its impact on well-being, nutrition, and quality of life. This study examined associations between parental educational attainment, oral health behaviors, dietary habits, and dental caries experience among children aged 5-7 years in Damascus, Syria. Methods: This clinic-based cross-sectional study included 150 children aged 5-7 years recruited from pediatric dental clinics between June 1 and November 1, 2025. Parents completed a structured questionnaire, and children underwent clinical examination using World Health Organization criteria. Primary-dentition caries (dmft) was specified as the primary outcome, whereas permanent-dentition caries (DMFT) was summarized separately. Bivariate analyses and multivariable Poisson regression with robust standard errors were performed. Results: Mean dmft was 3.79 {+/-} 1.89, and 145/150 children (96.7%; 95% confidence interval [CI], 92.4-98.6%) had dmft > 0. Mean DMFT was 0.10 {+/-} 0.36, and 12/150 children (8.0%; 95% CI, 4.6-13.5%) had DMFT > 0. In adjusted analyses (n = 149), toothbrushing no more than once daily (incidence rate ratio [IRR] = 1.38; 95% CI, 1.17-1.64; P < 0.001) and age 7 years versus 5 years (IRR = 1.23; 95% CI, 1.04-1.47; P = 0.018) were associated with higher dmft counts. Conclusions: In this clinic-based sample, childhood dental caries was highly prevalent. Less frequent toothbrushing and older age were independently associated with higher primarydentition caries counts. These findings support early caregiver-focused oral health promotion and preventive strategies targeting young children. Because of the cross-sectional design and nonprobability clinic sampling, the findings should not be interpreted as causal or as population prevalence estimates.

</details>

### [Inequalities Between Families in Survival and Longevity Are Partially Explained by Socioeconomic Position](https://www.medrxiv.org/content/10.64898/2026.12.11.26370208v1)
*Berg, n. v. d.; Dijk, I. K. v.; Rodriguez-Girondo, M. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.11.26370208 v1 · relevance 0.05

- **In one sentence**: A two-generation Dutch register study (N=1,331,995, up to 28 years of follow-up) testing whether family clustering of lifespan and longevity is partly explained by offspring socioeconomic position, and how well family-based longevity scores predict survival.
- **In plain words**: This study looks at why people in some families live longer than others, and whether money and education explain part of that pattern. Using population records from the Netherlands covering over 1.3 million people, the researchers compared ways of scoring family lifespan and longevity, and tracked how income, education and survival were linked across parents, siblings and partners. They report that income and education account for about 18% of the link between parents' longevity and offspring survival.
- **Why it matters**: Socioeconomic gaps in how long people live are large and run through families, so separating genetic-like family clustering from social advantage matters for public health policy. The paper's findings are observational, so they show association and partial mediation rather than cause, and the text does not establish how far the scores would transfer to other populations.
- **Background needed**: - Lifespan and longevity: total years lived versus living to an old age; longevity scores summarise how long relatives lived.
- Socioeconomic position (SEP): a person's social and economic standing, here measured by income and educational attainment.
- Register data: nationwide administrative records, here from Statistics Netherlands.
- Familial clustering: the tendency for lifespan to resemble that of relatives, which can reflect shared genes, environment or social conditions.
- Cox frailty model: a survival-analysis method that allows for unobserved shared risk within groups such as families.
- Mediation: the share of an association that passes through an intermediate factor (here, income and education).
- Within-family analysis: comparing siblings to hold shared family background constant. · level: research-level

<details><summary>Original abstract</summary>

Socioeconomic inequalities in lifespan and longevity are substantial and cluster within multigenerational families. Yet, the intergenerational dynamic between lifespan, longevity and socioeconomic position (SEP) remains poorly understood. Using two-generational population register data from Statistics Netherlands (N=1,331,995), with up to 28 years of mortality follow-up, we investigated associations of familial lifespan and longevity with offspring SEP, survival, and partner outcomes. To move beyond population-level familial correlations, we quantified lifespan and longevity clustering within families, enabling us to examine how these patterns relate to SEP and survival. First, we compared empirical scores with our recently developed Family Longevity Beta Score (FLBS) and Cox Frailty (CF) score. Both scores showed substantially stronger associations with survival in data with incomplete mortality follow-up and variable family sizes than empirical alternatives. In addition, higher parental and sibling lifespan and longevity scores were associated with greater offspring income and educational attainment. Second, higher individual- and family-level SEP was consistently associated with better survival, with income showing stronger associations than education, particularly in within-family analyses. Associations between sibling lifespan clustering and individual survival were substantially attenuated after accounting for income. Offspring income and education jointly mediated approximately 18% of the association between parental familial lifespan and longevity and offspring survival. Finally, higher familial lifespan and longevity scores were associated with better survival and higher SEP among offspring partners. Overall, these findings reveal a multigenerational and socially embedded pattern of survival and socioeconomic advantage, in which SEP contributes to familial lifespan and longevity inequalities that extend beyond biological relatives.

</details>

## Psychiatry and neurology

### [Greater OFF Burden Is Associated with Faster Decline in Balance and Freezing in Parkinsons Disease](https://www.medrxiv.org/content/10.64898/2026.12.11.26370063v1)
*Ledingham, D.; Sathyanarayana, S.; Iredale, R. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370063 v1 · relevance 0.17

- **In one sentence**: In 723 people with sporadic Parkinson's disease, greater time spent in "OFF" states was associated with faster worsening of balance and freezing of gait, while overall motor score slopes did not detectably change after first OFF.
- **In plain words**: Parkinson's disease medication wears off at times, leaving patients stiff and slow in "OFF" periods. This study followed 723 patients from a large research cohort to ask whether these OFF periods, and how much of the time people spend in them, go along with getting worse over time. The main finding is that people with more OFF burden showed faster decline in balance and walking freezing, though the overall motor score did not clearly speed up when OFF periods first began.
- **Why it matters**: Balance problems and freezing are among the hardest Parkinson's symptoms to treat and often drive loss of independence, so a measurable marker of who is declining faster could help with trial design and with deciding who might be considered for device-aided therapies. The text presents this as an association, not proof that OFF time causes the decline, and the findings would need confirmation in other studies.</why>
<parameter name="background">- Parkinson's disease: a progressive brain disorder affecting movement, largely from loss of dopamine-producing cells.
- "ON" and "OFF" states: levodopa (the main drug) works for a while (ON) and then wears off (OFF), when symptoms return.
- OFF burden: how much of the time, or how many OFF episodes, a person has, here measured from clinical exam items 4.3 and 4.4.
- PIGD score: a subscore of the motor exam covering postural instability (balance) and gait difficulty, including freezing.
- Mixed models: statistical models that track change over time in each person while accounting for repeated visits.
- Slope: the rate of change per year on a score.
- Dopamine-transporter binding: a brain imaging measure used as a marker of disease stage.
- Device-aided therapy: treatments such as infusion pumps or deep brain stimulation for severe fluctuations.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Background: Motor fluctuations develop concurrently with worsening balance and freezing of gait in Parkinson's disease. Objectives: To test whether OFF onset or OFF burden is associated with motor decline. Methods: In 723 participants with sporadic Parkinson's disease from the Parkinson's Precision Medicine Initiative, mixed models tested whether total motor examination and postural instability and gait difficulty (PIGD) slopes changed after first OFF, beyond disease duration. We then tested associations of average and accumulated OFF burden (items 4.3 + 4.4) with PIGD decline, adjusting for disease duration, dopamine-transporter binding and non-motor features. ON and practically defined OFF examinations were analysed separately. Results: First OFF occurred in 452 participants (62.5%). There was no evidence that the total-score slope changed after first OFF (ON +0.30 points/year, p=0.080; OFF +0.10, p=0.51). Each standard deviation of average OFF burden was associated with faster PIGD decline (ON 0.071 points/year, 95% CI 0.033-0.108; OFF 0.095, 0.058-0.133; both p<0.001), unattenuated by non-motor adjustment. In the ON state, early burden preceded later decline, and accumulated burden supported the association. Postural stability and freezing accounted for most of the association. Conclusions: Overall motor decline did not detectably accelerate when OFF periods began. Greater OFF burden was associated with faster decline in balance and freezing, independent of measured markers of disease stage. OFF burden may identify people at risk of mobility decline, including candidates for device-aided therapy. Trials assessing motor progression should measure OFF burden and prespecify its analysis.

</details>

### [Subthalamic Deep Brain Stimulation Modulates Disparity-Driven but not Blur-Driven Vergence in Parkinsons Disease](https://www.medrxiv.org/content/10.64898/2026.12.10.26370184v1)
*Quagraine, I.; Gupta, P.; Nambiar, P. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.10.26370184 v1 · relevance 0.12

- **In one sentence**: In 28 people with Parkinson's disease and bilateral subthalamic deep brain stimulation (STN DBS), stimulation ON versus OFF changed binocular (disparity plus blur) vergence more than monocular (blur-only) vergence, with baseline divergence gain partly predicting some stimulation-related responses.
- **In plain words**: This study looks at how the eyes turn inward to focus on near objects, and whether a brain implant used for Parkinson's disease changes that ability. Researchers recorded eye movements in 28 patients with the stimulator switched on and off, while they tracked targets moved toward and away from the face, with both eyes open and with one eye covered. They found the stimulator changed eye turning when both eyes were used, but had little effect when only one eye was used.
- **Why it matters**: Eye coordination is a sensitive window into how the brain's movement circuits work, and this suggests the stimulation may act more on depth cues from two eyes than on focus cues from one eye. The text does not show whether these eye effects matter for daily function, and the baseline predictors were exploratory and did not survive correction for multiple comparisons for clinical measures.
- **Background needed**: - Parkinson's disease: a neurological condition involving movement, with the subthalamic nucleus (STN) as a common target of deep brain stimulation, an implanted device that sends electrical pulses to a brain region.
- Vergence: the coordinated inward (convergence) or outward (divergence) turning of the two eyes to look at objects at different distances.
- Near point of convergence: the closest distance at which a person can keep both eyes aimed at a target.
- Disparity versus blur: two cues for depth and focus. Disparity is the slight difference between the two eyes' images; blur is the sharpness change of an image. Monocular viewing removes disparity, leaving blur only.
- Gain, latency, and gaze stability: gain is how fully the eyes match the target's movement, latency is the delay before the eyes start moving, and gaze stability refers to how steady the eyes are after they settle.
- Leave-one-patient-out cross-validation: a test method that checks whether a prediction holds for each person left out of the model in turn. · level: research-level

<details><summary>Original abstract</summary>

Purpose: We examined whether subthalamic deep brain stimulation (STN DBS) modulates disparity plus blur and blur-only vergence in Parkinsons disease (PD) and whether baseline measures predict DBS responses. Methods: We studied 28 participants with PD and bilateral STN DBS with stimulation ON and OFF. Near point of convergence was measured with a pen target. Video oculography recorded responses to target steps between 30 and 244 cm during binocular (disparity plus blur) and monocular (blur only) viewing. Exploratory predictor analyses adjusted for DBS off outcomes and used leave one patient out cross validation. Results: Under binocular viewing, DBS increased vergence gain, shortened latency, and improved post vergence gaze stability. DBS also improved the pen target near point of convergence. Under monocular viewing, DBS reduced post vergence eye velocity, with no change in gain or latency. Vergence gain was lower for divergence than for convergence across viewing and stimulation conditions. Baseline divergence gain improved prediction of the proportions of combined saccade vergence and wrong direction responses during stimulation, reducing held out mean squared error by 31.4% to 50.6%. No baseline clinical measure was significantly associated with DBS related changes after correction for multiple comparisons. Conclusions: STN DBS had broader effects on binocular vergence than on blur only vergence, suggesting preferential modulation of disparity driven vergence in PD.

</details>

## Oncology

### [Prospective In-silico Simulation of the LATIFY Trial Using Biomedical Knowledge Graph and Real-World Data-Driven AI Modeling](https://www.medrxiv.org/content/10.64898/2026.12.10.26370125v1)
*Perlman, A.; Shoshan Hazan, M.; Neuman, H. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.10.26370125 v1 · relevance 0.05

- **In one sentence**: A prospective, prespecified AI simulation built from real-world patient data and a biomedical knowledge graph predicted before readout that the phase III LATIFY trial (ceralasertib plus durvalumab vs docetaxel in previously treated NSCLC) would not show significant overall or progression-free survival benefit, and the trial's later results matched that prediction.
- **In plain words**: Drug trials are expensive, and companies often need to guess early whether a large late-stage study will succeed. This paper reports a computer model that tried to forecast the results of one such lung cancer trial before its results were public. The model predicted no significant survival benefit, and the trial's reported results later showed no significant benefit either.
- **Why it matters**: It is one of the few reports where a simulation's forecast was written down and tested against a real trial before the outcome was known, which is the kind of check that matters for judging such tools. The text reports only one trial prediction as a prospective test, so it is too early to say how well this approach generalizes; its possible value is in go/no-go and portfolio decisions, which the authors suggest but do not test.
- **Background needed**: - Phase III trial: a large, late-stage randomized study comparing a new treatment with a standard one.
- Overall survival (OS): time until death from any cause; progression-free survival (PFS): time until the disease worsens or the patient dies.
- Hazard ratio (HR): a comparison of event rates over time between arms; HR near 1 means little difference, and a 95% confidence interval (CI) and p-value show how uncertain or significant that difference is.
- Real-world data (RWD): patient records gathered during routine care rather than in controlled trials.
- In-silico simulation: a computer model that creates virtual patients and runs a virtual trial.
- Knowledge graph: a network of linked biomedical facts used to represent drugs and biology.
- ROC-AUC: a 0 to 1 score of how well a model separates patients who have an event from those who do not; higher is better.
- F1 score and accuracy: summary measures of how often the model's yes/no calls on trial benefit were correct.
- NSCLC: non-small cell lung cancer; anti-PD-(L)1 therapy is an immunotherapy class. · level: research-level

<details><summary>Original abstract</summary>

Background. Reliable prediction of phase III oncology trial outcomes remains an unmet need, and prospective validation of in-silico trial simulation is limited. LATIFY evaluated ceralasertib plus durvalumab versus docetaxel in patients with advanced or metastatic NSCLC whose disease had progressed after anti-PD-(L)1 therapy and platinum-based chemotherapy. We prospectively assessed whether a prespecified, real-world data-driven simulation could predict the trial's overall survival (OS) and progression-free survival (PFS) results before public disclosure. Methods. We developed a semi-mechanistic AI simulation model that integrates patient-level clinical histories with biologically informed drug representations to model OS and PFS. The model's patient-level outcome prediction performance was evaluated against a hold-out set of real-world patients. The model's trial level prediction performance was evaluated against past randomized NSCLC studies. The LATIFY trial was then simulated prospectively using the trial's prespecified eligibility criteria and endpoint definitions, before trial readout and without access to interim or unpublished results. Virtual comparator and investigational cohorts were generated to estimate survival curves, hazard ratios, 95% confidence intervals, p-values, and median survival. Results. Patient-level predictive performance of survival demonstrated sustained discrimination across follow-up, with time-dependent ROC-AUC values ranging between 0.74 and 0.8 across time bins. At the trial level, simulated and observed outcomes were concordant. Across 16 pairwise comparisons from 14 NSCLC trials, the model predicted statistically significant treatment benefit with an F1 score of 0.86 and accuracy of 0.94 for OS, and an F1 score of 0.82 and accuracy of 0.81 for PFS. The prospective LATIFY simulation was completed before trial readout using a virtual cohort of patients based on RWD patients meeting eligibility criteria. For OS, the simulation predicted no significant treatment effect. The predicted hazard ratio was 0.91 (95% CI, 0.74-1.12; p=0.38), and median OS was 10.7 months for docetaxel and 12.8 months for ceralasertib plus durvalumab. The subsequently reported trial result was closely aligned, with an observed hazard ratio of 0.90 (95% CI, 0.75-1.09; p=0.287) and median OS of 10.0 and 11.1 months, respectively. For PFS, the simulation predicted no significant treatment effect. The predicted hazard ratio was 1.07 (95% CI, 0.85-1.33; p=0.58), and the median PFS was 3.8 months (95% CI, 3.4-4.2) for docetaxel and 4 months (95% CI, 3.6-4.4) for ceralasertib plus durvalumab. The observed PFS similarly showed no significant difference between treatment and control with a hazard ratio of 0.87 (95% CI, 0.73-1.04; p=0.133), and median PFS of 4.1 months in both arms. Both analyses indicated no statistically significant OS or PFS benefit. Conclusions. In a fully prospective setting, the prespecified in-silico simulation correctly predicted that LATIFY would fail to demonstrate statistically significant improvements in either OS or PFS. This prospective prediction of phase III trial failure before public readout highlights the potential of in-silico simulation to strengthen go/no-go decision-making, improve portfolio prioritization, and reduce the clinical, financial, and operational costs of advancing unlikely-to-succeed oncology programs.

</details>

### [Implementation of automated CAR T-cell manufacturing within an ongoing Phase 2 trial of CD19 CAR T: a split-source comparability study](https://www.medrxiv.org/content/10.64898/2026.12.12.26370016v1)
*Danis, S.; Ogen, T.; Keizer, D. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.12.26370016 v1 · relevance 0.03

- **In one sentence**: A split-source comparability study that moved an established manual CD19 CAR T manufacturing process onto the automated Cocoon bioreactor platform within an ongoing phase 2 trial, reporting early clinical responses and hands-on time against the manual reference method.
- **In plain words**: CAR T therapy is a treatment where a patient's own immune cells are engineered in the lab to attack cancer, but making them is costly, labor-intensive, and hard to access. This study adapted a known manual lab method for making one such product to an automated machine called the Cocoon Platform, and ran it alongside the manual method for 14 enrolled patients. The automated route needed fewer cleanroom entries and about 9 hours of hands-on work per product, versus 13 hours manually.
- **Why it matters**: It offers comparability data, the kind of head-to-head evidence that hospitals would need before moving cell therapy production closer to the bedside, which could widen access. The text reports small-group clinical responses only, and because the study has 14 patients with unequal groups (10 infused with automated product, 4 with manual), it is not clear how far the results generalize.
- **Background needed**: - CAR T therapy: patient's own T cells (a type of immune cell) are genetically modified to recognize and attack cancer cells; CD19 is a protein on certain blood cancers that serves as the target.
- Manual vs. automated manufacturing: manual production is done by technicians in a cleanroom; automated systems run the steps inside a closed machine (a bioreactor), which can cut labor and contamination risk.
- Point-of-care manufacturing: producing the therapy near or at the treating hospital rather than in a distant central facility.
- Phase 2 trial: a clinical study testing whether a treatment works in a moderate number of patients, after early safety testing.
- Split-source comparability study: the same patient's cells are divided and processed by two methods in parallel to check that the results match.
- Complete response: disappearance of detectable cancer signs after treatment; "28 days" and "three months" are time points after infusion.
- Cleanroom entry and hands-on time: measures of how often staff must enter the sterile room and how many hours of direct work each batch requires. · level: research-level

<details><summary>Original abstract</summary>

Background. Point-of-care manufacturing of autologous CAR T therapy using automated bioreactor systems is an emerging solution to the challenges of high cost and limited access to commercial CAR T therapies. However, the complexity of manual manufacturing methods and the lack of comparability data between established manual processes and automated bioreactors remain key barriers to wider adoption of point-of-care manufacturing. To address these challenges, a manual manufacturing method for CAR T production was adapted to a scalable automated bioreactor and incorporated into clinical trial production. Results. We adapted an existing manual CAR T manufacturing process to the Cocoon Platform, an automated end-to-end bioreactor, for an established CD19 CAR T product. We enrolled 14 patients with CD19-positive malignancies in an existing phase 2 clinical trial. We manufactured parallel CD19 CAR batches using the new Cocoon-based method and the reference manual method as a backup. Of the 14 enrolled patients for whom we generated products from parallel Cocoon and manual manufacturing, ten were infused with Cocoon-manufactured products, and four were infused with manual-manufactured products. Clinical outcomes for the Cocoon-manufactured products included six complete responses and three partial responses at 28 days after infusion. Two of the patients with partial response achieved a complete response by three months after infusion. The Cocoon-based process required five cleanroom entries and nine hours of hands-on time per product. By comparison, the reference manual process required eight cleanroom entries and 13 hours of hands-on time. Conclusions. The Cocoon Platform automated manufacturing method produced promising CD19 CAR T clinical outcomes compared to a reference manual method with lower hands-on time and a 60% complete response rate at 28 days and 80% complete response by three months.

</details>

## Health informatics and medical AI

### [Prioritizing patients by baseline gene expression across diseases: Promise and limitations](https://www.medrxiv.org/content/10.64898/2026.12.09.26370075v1)
*Skolnick, J.; Zhou, H.; Srinivasan, B. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.09.26370075 v1 · relevance 0.04

- **In one sentence**: A retrospective evaluation across 39 public datasets (cancer, sepsis, coronary artery disease, inflammatory disorders) tests whether baseline RNA expression profiles can rank patients by likely outcome on held-out data.
- **In plain words**: Before a patient starts treatment, can a blood or tissue reading of their gene activity (their RNA profile) hint at whether they will respond well or poorly? The authors ranked patients by these pre-treatment readings across 39 public datasets, then checked the ranking against outcomes that had been hidden from the model. The bottom tenth of the ranking had unfavorable outcomes more often (55% vs 40% overall), and the top tenth had favorable outcomes more often (72% vs 61% overall), with the middle of the ranking being much less informative.
- **Why it matters**: Choosing treatments before they are given is a central clinical problem, and the gap between groups is real but modest, so the paper argues for prospective trials rather than clinical use. It is a useful check on how far gene-expression signals can go across very different diseases.
- **Background needed**: - RNA expression: a measure of how actively each gene is being used in cells, often taken from blood or tissue samples.
- Baseline: the measurement taken before treatment starts.
- Ranking and deciles: patients sorted by a predicted score, then split into tenths; the "bottom tenth" and "top tenth" are the lowest and highest scoring groups.
- Held-out (withheld) outcomes: results the model never saw during its fitting, used to test it honestly.
- Prognostic vs. diagnostic vs. treatment-response settings: whether the goal is predicting disease course, identifying disease presence, or predicting response to a therapy.
- Prospective study: a study that follows patients forward in time under a planned protocol, the stronger test the authors call for. · level: research-level

<details><summary>Original abstract</summary>

Before treatment begins, can a patients RNA profile help identify whether that patient is likely to respond to a particular therapy? We evaluated this question using 39 public datasets covering cancer, sepsis, coronary artery disease, and inflammatory disorders. We ranked patients using RNA measurements taken at baseline and evaluated the rankings in patients whose outcomes had been withheld. Across treatment, prognostic, and diagnostic settings, unfavorable outcomes occurred in 55% of patients in the bottom tenth of the ranking, compared with 40% overall. Favorable outcomes occurred in 72% of patients in the top tenth, compared with 61% overall. In treatment datasets with clinical information, adding RNA improved identification of likely responders and likely nonresponders. Predictions were less informative for patients in the middle of the ranking. These findings support prospective studies to determine whether pretreatment RNA can help clinicians identify patients most and least likely to respond to a given therapy.

</details>

## Econometrics and applied economics

### [Distance Covariance for ICA-based Identification: Asymptotic Theory and Estimation](https://arxiv.org/abs/2612.18562)
*Mario Martinoli, Damiano Di Francesco, Alessio Moneta et al.* · `econ.EM` · arXiv:2612.18562v1 · relevance 0.11

- **In one sentence**: The paper derives the asymptotic (large-sample) distribution of a distance-covariance-based estimator for independent component analysis, including the effect of estimating VAR reduced-form innovations, to support inference on the contemporaneous impact matrix and impulse responses.
- **In plain words**: Economists often want to tease apart the separate shocks that drive a set of linked time series, such as inflation and interest rates. This paper studies a statistical method that separates hidden, mutually independent sources from observed mixed data, and it proves how accurate that method's estimates are in large samples. The authors also report Monte Carlo simulations, which are computer experiments on artificial data, suggesting the method performs favorably in finite samples against other semi-nonparametric alternatives.
- **Why it matters**: Being able to attach valid confidence intervals to estimated shock effects matters for applied macroeconomic work that relies on this kind of identification. The text itself does not go beyond the theory and simulations, so its practical reach in real applications is not shown here.
- **Background needed**: - Vector autoregression (VAR): a model where each variable is predicted from its own and others' past values; its residuals are the "reduced-form innovations."
- Structural shocks and impact matrix: the underlying independent shocks and how they feed into the variables contemporaneously.
- Independent component analysis (ICA): a method that recovers hidden independent sources from mixtures, here used to identify shocks from VAR residuals.
- Distance covariance: a measure of dependence that is zero only when two variables are independent.
- Asymptotic theory: results describing how an estimator behaves as sample size grows, used to build confidence intervals.
- Impulse response: the path over time of a variable's reaction to a one-off shock. · level: research-level

<details><summary>Original abstract</summary>

We establish the asymptotic properties of the distance covariance estimator for independent component analysis (ICA). We first derive its limiting distribution in a general setting and then extend the analysis to the case in which the independent components are estimated from the vector autoregressive (VAR) reduced-form innovations. Our results account for the estimation uncertainty of the reduced-form parameters and provide the basis for statistical inference on the contemporaneous impact matrix and the associated impulse responses. Monte Carlo simulations show that our estimator performs favorably in finite samples relative to alternative (semi-)nonparametric ICA estimator. Our outcomes provide a theoretical foundation for applications of ICA to models identification.

</details>

### [Two Routes to Validity: Nonstandard Standard Errors Are More Robust Than We Think](https://arxiv.org/abs/2612.17969)
*Peng Ding, Lihua Lei, Zifeng Zhang et al.* · `econ.EM` · arXiv:2612.17969v1 · relevance 0.05

- **In one sentence**: The paper gives a unified explanation for why nonstandard (clustered, two-way clustered, HAC, and spatial) standard errors remain valid under design-based restrictions, via an approximate symmetry between the regressor of interest and the errors in the regression t-statistic.
- **In plain words**: Researchers often estimate how strongly one factor affects an outcome and then report how uncertain that estimate is. Standard formulas for that uncertainty assume tidy, independent data, which is often not true, so special "nonstandard" formulas are used instead. This paper explains why those special formulas often still give valid answers, by showing that the test statistic behaves symmetrically in the factor of interest and in the unexplained errors.
- **Why it matters**: The paper addresses why several specific robust-inference methods keep working across many applications, which matters for anyone reporting uncertainty in economic or social data. The text argues that the practical lesson is that it may be easier to justify assumptions about how the factor of interest was assigned than about unobserved errors, but the text does not show how widely this guidance applies beyond its four applications.
- **Background needed**: - Regression: a method for estimating how one variable relates to another while holding other variables fixed.
- Standard error: a measure of how much an estimate would vary across repeated samples; it underlies confidence intervals and t-tests.
- t-statistic: the estimate divided by its standard error, used to test whether an effect differs from zero.
- Heteroskedasticity: unequal spread of errors across observations.
- Clustered and dependent data: observations grouped (e.g., by district) or correlated across time or space, so they are not independent.
- Model-based vs. design-based inference: model-based inference relies on assumptions about the random errors; design-based inference relies on how treatment was randomly or systematically assigned.
- Asymptotic exactness / conservativeness: a test is asymptotically exact if its error rate matches the target in large samples, and conservative if it rejects less often than targeted. · level: research-level

<details><summary>Original abstract</summary>

Nonstandard standard errors, a term coined by Angrist and Pischke (2009), were developed to accommodate heteroskedasticity and dependence in regression errors, yet many works have shown they continue to deliver valid inference without these assumptions when other restrictions are imposed on the regressor of interest, as common in design-based inference. Are these isolated surprises, or do they follow from a general principle? We provide a simple unified explanation for this robustness. Placing model-based and design-based inference in a common framework that does not require the observations to be independent or identically distributed, we establish an approximate symmetry of the regression t-statistic in the regressor of interest and the errors after adjusting for additional covariates. This symmetry yields two routes to validity: conditioning on the regressor and restricting the errors, or conditioning on the errors and imposing analogous restrictions on the regressor. We formalize the validity, in the form of asymptotic exactness or conservativeness, for regression t-tests with one-way clustered, two-way clustered, temporal HAC, and spatial correlation robust standard errors under parallel low-level assumptions. Importantly, the theoretical symmetry reveals a practical asymmetry: restrictions on unobserved errors are often difficult to justify, whereas the observed regressor and institutional knowledge of its assignment mechanism may offer a more transparent basis for choosing standard errors. We illustrate this alternative route in four applications with clustered, temporal, and spatial dependence.

</details>

## Economic theory

### [Territories of Competing Cascades above the Epidemic Threshold](https://arxiv.org/abs/2612.18328)
*Anirban Karmakar* · `math.PR` · arXiv:2612.18328v1 · relevance 0.04

- **In one sentence**: Studies a game where two parties seed competing independent cascades on a sparse stochastic block model above the epidemic threshold, characterising seed territories beyond the leading lottery-contest approximation via eigenvalue-driven corrections, analytic continuation through random protection sets, and an exact share-plus-transfer payoff decomposition.
- **In plain words**: Two parties each try to spread a rival message through a network of people, where each message passes from person to person like a contagion. The paper asks how the parties should split their seeding budget across communities, and how the answer changes once the spread is strong enough to reach most of the network. Its main finding is that a simple "lottery" approximation, where each party's share follows the network's leading growth pattern, is refined by explicit correction terms whose size and pattern are predicted from the network's structure.
- **Why it matters**: The text claims that the seeding game has a tractable structure, including when the larger party is favoured and when equilibria exist, which may matter for models of competitive information campaigns and marketing. The text does not show how far these results hold outside the stochastic block model or the village-network illustration it mentions, so the scope of applicability is uncertain.
- **Background needed**: - Stochastic block model: a random network model where people belong to communities, with more links within communities than across them.
- Epidemic threshold: the point where a contagion (here, a message) can spread to a large share of the network rather than dying out.
- Giant component: the single large connected region that a spreading process reaches once it is above threshold.
- Offspring matrix and Perron vector: a matrix describing how many new spreaders each group produces, and its leading eigenvector, which gives the relative weight of each group in the long-run spread.
- Eigenvalues inside or outside the unit disc: values determining whether spread in a given direction fades out or keeps growing across generations.
- Lottery contest and Blotto game: competition models where each side's chance of winning depends on its share of resources, and in Blotto games, resources are split across several battlefields.
- Strategic complements and substitutes: whether one party's extra effort makes the other's effort more or less valuable.
- Pure equilibrium: a stable outcome where neither party gains by changing its strategy alone. · level: research-level

<details><summary>Original abstract</summary>

Two parties seed rival messages that spread as competing independent cascades on a sparse stochastic block model. Above the epidemic threshold the resulting seeding game is, to first order, a lottery contest for the giant component in which a seed's weight is the Perron vector of the offspring matrix. We characterise seed territories beyond this first order. When every other eigenvalue lies inside the unit disc, territories are the lottery share plus an explicit periphery term. In general each eigenvalue outside the unit disc adds a log-periodic correction of predictable order, so the lottery approximation converges at rate $O(\varepsilon)$, $O(\varepsilon\log(1/\varepsilon))$ or $O(\varepsilon^{1-\alpha})$ in the seed density, and a negative eigenvalue makes the correction alternate with the parity of the number of generations before saturation. When each community is viral on its own the contest is tilted toward slower-growing communities, and as cross links weaken it becomes a lottery Blotto game of separate contests. A representation of territories by random protection sets extends them analytically to complex and slightly negative densities; a normal-families argument then shows that, for small budgets and at every allocation, the exact game has the lottery's curvature, so the favourite sees strategic complements, the underdog strategic substitutes, and a pure equilibrium exists. At moderate budgets an exact decomposition splits each party's payoff into a growth-weighted share of total reach plus a zero-sum transfer; the share term explains why the larger party is the favourite and diversifies toward the planner's target, while the transfer, small in levels, carries much of the marginal incentive. Village networks from India illustrate the regime in which each caste bloc is viral on its own.

</details>

## Game theory and algorithmic economics

### [Fair Division with Convertible Resources](https://arxiv.org/abs/2612.18418)
*Rong Luan, Minming Li, Xiaohui Bei* · `cs.GT` · arXiv:2612.18418v1 · relevance 0.16

- **In one sentence**: The paper studies envy-free fair division of indivisible goods and chores that may be converted into divisible resources at a multiplicative cost, and bounds how many conversions are needed for exact envy-freeness with additive valuations.
- **In plain words**: When a fair split must divide up items that cannot be cut, one option is to convert some of them into material that can be shared, though conversion loses or adds value. The paper asks how many items must be converted so that no one envies anyone else's share. It gives counts that depend on the number of people, not on the number of items, and shows these counts cannot be improved in general.
- **Why it matters**: Exact fairness is hard when goods are indivisible, and this work quantifies the cost of making items divisible through conversion, a trade-off that may matter in practical allocation problems. The text does not indicate specific applications, so its practical reach is uncertain.
- **Background needed**: - Fair division: splitting goods or chores among agents so that each prefers their own share (envy-freeness means nobody prefers another's share).
- Goods vs. chores: goods are things people want; chores are burdens people want to minimize.
- Indivisible vs. divisible items: indivisible items must go whole to one person; divisible ones can be split fractionally.
- Additive valuations: an agent's value for a bundle is the sum of its values for the items in it.
- Pareto efficiency: no allocation makes someone better off without making someone else worse off.
- Asymptotically tight: the bound's dependence on the number of agents cannot be substantially lowered in the worst case. · level: research-level

<details><summary>Original abstract</summary>

Indivisibility of resources is a fundamental obstacle to exact fairness in fair division, yet in many applications an indivisible item can be made shareable and hence divisible by reorganization or transformation. Such a conversion, however, may destroy value or create additional cost. Motivated by this trade-off, we study fair division with convertible items: goods or chores are initially indivisible, but items are allowed to be converted into divisible resources and allocated fractionally, subject to a multiplicative penalty. A converted good retains an $\alpha$ fraction of its value ($0<\alpha\leq 1$), whereas a converted chore incurs $\alpha$ times its original cost ($\alpha\geq 1$). Our central question is how many conversions are needed to guarantee exact envy-freeness. For additive goods with $n$ agents, we show that converting at most $n\lceil 1/\alpha\rceil$ items always suffices, independently of the total number of items. Moreover, for every fixed $\alpha\in(0,1]$, there are instances requiring a number of conversions linear in the number of agents, so this dependence on $n$ is asymptotically tight. For additive chores with $n$ agents, we show that $n-1$ conversions always suffice, while $\left\lceil (n-1)/\alpha\right\rceil$ may be necessary; hence, the dependence on $n$ is again asymptotically tight for every fixed $\alpha$. Finally, we examine Pareto efficiency and show that envy-freeness is compatible with a natural restricted Pareto optimality guarantee, but may conflict with stronger Pareto requirements.

</details>

### [The Fragility of EF1 Allocations](https://arxiv.org/abs/2612.18859)
*Alexander Konev, Tomasz Ponitka, Bart De Keijzer et al.* · `cs.GT` · arXiv:2612.18859v1 · relevance 0.10

- **In one sentence**: The paper shows that EF1 (envy-freeness up to one good) fair allocations of indivisible goods are fragile under small value perturbations, and compares the repair cost of maximum Nash welfare and round-robin rules under infinitesimal and arbitrary perturbations.
- **In plain words**: When people split a set of indivisible items fairly, a popular standard says no one should envy another after removing at most one item from that person's share. This paper shows that this standard can be fragile: a tiny change in one person's valuation of a single item can break it, and with just two people, fixing it may require moving up to a third of all items. The authors then compare how costly repairs are under two common splitting methods.
- **Why it matters**: The result matters for anyone using fair-division rules in practice, where values are estimates and may shift. It is worth attention because it ranks well-known rules by how robust they are, but the text alone does not show how these findings play out in real applications.
- **Background needed**: - Fair division: splitting goods among agents so that each feels treated fairly.
- Indivisible goods: items that cannot be cut into pieces, such as a house or a single gift.
- Envy-freeness up to one good (EF1): no agent would prefer another's bundle after removing at most one item from it.
- Perturbation: a small change in someone's stated value for one item.
- Repair cost: how many items must be reallocated to restore EF1 after such a change.
- Maximum Nash welfare and round-robin: two specific rules for producing allocations.
- Infinitesimal vs. arbitrary perturbation: a vanishingly small change versus a change of any size. · level: research-level

<details><summary>Original abstract</summary>

Envy-freeness up to one good (EF1) is the gold standard for fair division of indivisible goods. The central message of this paper is that EF1 can nevertheless be fragile: an arbitrarily small perturbation in one agent's value for a single item can break EF1, and even with only $n=2$ agents, restoring EF1 may require reallocating $1/3$ of all items in the worst case. Although there always exists an allocation that is EF1 both before and after the perturbation, identifying such an allocation requires knowing in advance which item's value will change. We therefore establish a hierarchy of robustness among widely used fair-division rules. For maximum Nash welfare, the repair cost is tightly bounded by 1 for every $n\geq 2$ under infinitesimal perturbations, but rises to $m/2-O(1)$ under arbitrary perturbations, where $m$ is the number of goods. By contrast, for round-robin, the repair cost is $\Theta(n)$ in both regimes, depending on the number of agents, not goods.

</details>

## Mathematical finance

### [Feynman-Kac forward-backward interference for quantum option pricing](https://arxiv.org/abs/2612.18482)
*Boualem Djehiche, Bj\"orn L\"ofdahl* · `q-fin.CP` · arXiv:2612.18482v1 · relevance 0.17

- **In one sentence**: The paper builds a quantum circuit that prices European puts and calls by interfering forward and backward Feynman-Kac evolutions, using put-call parity, a Green-function correction for the payoff kink, a Fourier-series approximation, and Schrödingerization, and checks the result against Black-Scholes on a put.
- **In plain words**: The paper is about pricing a financial option, a contract whose value depends on where a stock price goes, using a quantum computer rather than classical methods. The authors split the pricing calculation into a forward part and a backward part that meet at an intermediate date, then combine them with an interference effect, the same wave-combining principle behind quantum circuits. They test the method on a Black-Scholes put and separate the errors coming from the circuit, the grid, and the approximation.
- **Why it matters**: Option pricing is a standard numerical task in finance, so a quantum method that is checked against a known exact formula is of interest to people working on quantum algorithms for finance. The text claims exact recovery of the Fourier-approximated price under idealised conditions (continuous auxiliary coordinate, exact propagation); it does not show a speed advantage over classical pricing, and the practical benefit remains unclear from the text.
- **Background needed**: - Option: a contract paying depending on a future asset price; a put pays when the price falls, a call when it rises.
- Black-Scholes formula: the standard closed-form price for such options, used here as the reference answer.
- Feynman-Kac formula: a link between random price movements and a partial differential equation for the option value; "forward" and "backward" are the two directions in which this equation can be run.
- Put-call parity: a fixed relation between put and call prices that lets the calculation focus on their shared part.
- Intrinsic value: the immediate payoff if exercised now; subtracting it leaves the time value.
- Dirac source and Green function: a sharp point input to an equation and the standard tool for handling it.
- Fourier series: writing a function as a sum of waves, used here to approximate the equation.
- Schrödingerization: a technique that rewrites a non-quantum (diffusion-type) equation as a Schrödinger-type equation so a quantum circuit can simulate it.
- Interference and statevector simulation: quantum circuit concepts for combining amplitudes; a statevector simulation is run on a classical computer that tracks the full quantum state. · level: research-level

<details><summary>Original abstract</summary>

We study quantum option pricing using the forward and backward forms of the Feynman-Kac formula. By conditioning at an intermediate date, the option value can be expressed as a pairing between a discounted forward distribution and a backward continuation value. We construct a quantum circuit that retains both evolutions in superposition and estimates their pairing by interference. For European puts and calls, put-call parity allows us to work with the common time value, which vanishes as the spot tends to zero or infinity. Subtracting intrinsic value introduces a Dirac source, which we remove by a Green-function correction. We approximate the remaining pricing equation by a Fourier series and apply Schr\"odingerization to solve it using a quantum circuit. We show that, with a continuous auxiliary coordinate and exact propagation, the interference measurement recovers the option price given by the Fourier approximation for any choice of intermediate date. For a Black-Scholes put, we compare the prices obtained from Qrisp statevector simulations with those obtained by solving the same equations directly on the auxiliary grid, by solving the Fourier pricing equation without the auxiliary coordinate, and by the Black-Scholes formula. This separates errors due to the circuit, the auxiliary grid and the Fourier approximation.

</details>

## Financial markets

### [From Prompt to Portfolio: Generative AI and Retail Investment](https://arxiv.org/abs/2612.17424)
*Valerie Baldinger* · `q-fin.GN` · arXiv:2612.17424v1 · relevance 0.10

- **In one sentence**: A study of how retail investors' adoption of generative AI for financial advice, staggered over time, relates to shifts in their new investments away from individual stocks toward low-cost index funds, using linked prompt, answer, and trading data.
- **In plain words**: This paper asks whether everyday investors actually follow advice they get from generative AI chatbots. The author looks at when different individual investors started using these tools, and then compares their trading and holdings before and after. The reported finding is that AI advice moved new money away from single company stocks and toward cheap index funds, and that people carried out much of the advice.
- **Why it matters**: It speaks to whether AI tools change real household financial decisions, not just what people say they would do. The text does not show how large or lasting the effects are, so the scope should be checked in the full paper.
- **Background needed**: - Retail investors: individual people investing their own savings, not professional firms.
- Generative AI: chatbots (such as large language model tools) that write answers to typed questions, called prompts.
- Index funds: low-cost funds that hold a broad basket of stocks, often seen as a cheap, diversified choice.
- Individual stocks: shares in a single company, which are typically riskier than a diversified fund.
- Staggered adoption: different people starting to use the tool at different times, which lets researchers compare users before and after.
- Portfolio holdings: what an investor owns at a given time. · level: intermediate

<details><summary>Original abstract</summary>

Generative AI has become one of the most rapidly adopted technologies, and this adoption extends to financial advice. Do individuals act on this advice? I study the staggered adoption of generative AI for financial advice by retail investors and its effects on their investment decisions and portfolio allocations. AI advice shifts new investment away from individual stocks and toward low-cost index funds, with corresponding changes in portfolio holdings. Using data linking investors' prompts and AI answers to their transactions and portfolio holdings, I find high rates of advice implementation.

</details>

### [From statistical risk to trading regret under transaction costs](https://arxiv.org/abs/2612.17402)
*Kiseop Lee* · `q-fin.PM` · arXiv:2612.17402v1 · relevance 0.10

- **In one sentence**: The paper defines "trading regret" as the profit shortfall of an uninformed trader who must estimate a mean-reverting price model's parameter on the fly, compared with an informed trader who knows it, under proportional transaction costs, and derives a logarithmic regret rate with an explicit constant for fixed-interval parameter updates.
- **In plain words**: The paper asks how much money a trader loses by not knowing the true rules of a price that tends to snap back toward an average, while still having to trade and pay fees. It compares a trader who knows the rules with one who learns them from the price history as it arrives. The authors show the loss grows roughly logarithmically over time and give an explicit constant for it, and they illustrate this with a few standard price models.
- **Why it matters**: It gives a quantitative way to price the cost of not knowing a market model, which connects statistical estimation error to actual trading profit. The text does not show how it performs on real market data, so its practical reach is unclear from this description alone.
- **Background needed**: - Mean-reverting process: a price series that is pulled back toward a long-run level, like a spring returning to rest.
- Transaction costs: fees or spreads paid on each trade, which make frequent trading unprofitable.
- Trading bands: price thresholds at which the trader buys or sells to bring inventory back.
- Regret: the gap between what a strategy earns and what the best possible strategy (here, one with full knowledge) would have earned.
- Logarithmic regret: the shortfall grows very slowly, roughly with the log of the time horizon.
- Ornstein–Uhlenbeck model: a standard continuous-time model of a mean-reverting price.
- Local time: a measure of how long a continuous process spends near a level, used here to build a simple estimator. · level: research-level

<details><summary>Original abstract</summary>

We study the cost of information asymmetry between two traders in a mean-reverting market with transaction costs. The informed trader knows the true model parameter, whereas the uninformed trader estimates it sequentially from the observed price process. We measure the economic cost of this informational difference by trading regret, defined as the uninformed trader's expected net-profit shortfall from the informed finite-horizon optimum. We derive a risk-to-regret relation using policy-specific Poisson correctors that account for inventory resets when trading bands change. Stationarity of the corrector at the informed optimum permits fixed-interval parameter updates and yields logarithmic regret with an explicit leading constant. For symmetric mean-reverting diffusions, an exact deficit identity gives a finite-horizon certificate for the informed value. Sign-drift and Ornstein--Uhlenbeck models provide explicit examples, with local time yielding a particularly simple estimator in the sign-drift case.

</details>

## Signal processing

### [Bayesian Learning of Graph-Based Interaction Potentials with Applications to Studying Animal Behavior](https://arxiv.org/abs/2612.18719)
*Daniel Waxman, Matthew Levine, Kurt Butler et al.* · `eess.SP` · arXiv:2612.18719v1 · relevance 0.16

- **In one sentence**: The paper treats learning the rules of interacting agents (such as animal groups) as a Bayesian inverse problem, jointly inferring an interaction graph and the functional form of pairwise messages, framed from a graph signal processing perspective.
- **In plain words**: The paper looks at how to work out the rules that govern groups of interacting things, such as animals moving together, using only observed data. The authors model each individual as a node in a network, with influences passed along the links, and they estimate both which links matter and what form the influence takes. They test the approach on simulated data and on real datasets.
- **Why it matters**: Reverse-engineering behavioral rules from tracking data is a practical problem in animal behavior and collective motion. The graph signal processing framing is a new angle, and the text says it recovers existing models and proposes new ones, though the text does not report how well these compare with other methods.
- **Background needed**: - Interacting agents: many individuals whose movements depend on their neighbors, producing group patterns like flocking.
- Graph: a set of nodes (individuals) connected by edges (who influences whom).
- Graph signal processing: extending signal analysis (filtering, smoothing) from regular time or space to data living on networks.
- Inverse problem: inferring hidden causes (the rules) from observed effects (the trajectories).
- Bayesian inference: estimating unknowns while stating prior beliefs and updating them with data, giving a distribution over possible answers rather than a single value. · level: research-level

<details><summary>Original abstract</summary>

Systems of interacting agents --- for example, populations of animals --- form a mathematically interesting class of dynamical systems with complex emergent behaviors. We consider the "identification" problem, where the underlying dynamics must be recovered from data. We take a graphical approach to this problem, viewing interactions as messages passed over a graph; furthermore, we treat this problem as a Bayesian inverse problem, where the graph structure and the functional form of the messages are jointly inferred. This results in a new graph signal processing (GSP) perspective on the interacting agents problem. We explore how to recover models present in the literature, introduce new models that arise naturally from the GSP framing, and train and evaluate these models on a mix of synthetic and real-world datasets.

</details>

### [Attention-based Multi-Anchor Direct-Path Detection for Robust TDoA Localization](https://arxiv.org/abs/2612.17427)
*Ali Sourchap, Omid Esrafilian, David Gesbert* · `eess.SP` · arXiv:2612.17427v1 · relevance 0.05

- **In one sentence**: An attention-based neural network that jointly processes channel impulse responses from multiple anchors to pick out the direct radio path and weight TDoA positioning, evaluated on ray-traced indoor scenes.
- **In plain words**: Indoor positioning systems estimate where a device is by timing radio signals that reach several fixed anchors, but walls can bounce signals so the timing looks later than the true direct path. This paper proposes a neural network that looks at the signal readings from all anchors together, rather than one anchor at a time, to find the direct path and judge whether each anchor has a clear view. On simulated indoor scenes, the authors report about 92% accuracy in finding the direct path, about 96% accuracy in telling line-of-sight from blocked signals, and a 2.33 m mean localization error.
- **Why it matters**: Reflections that bias timing are a known obstacle to accurate indoor positioning, so a method that uses cross-anchor structure could matter for that problem. The text reports that it holds up better than baselines in an unseen environment, but the evidence is from ray-traced simulations, so how it performs in real buildings is not shown here.
- **Background needed**: - TDoA (time difference of arrival): locating a device by comparing when a signal reaches different fixed receivers (anchors).
- Channel impulse response (CIR): a recording of how a radio signal's energy arrives over time, including delayed reflections.
- Direct path / line-of-sight (LoS): the shortest, unobstructed signal route; NLoS means the route is blocked or reflected.
- Multipath: signals arriving via several bounced routes, which can make the wrong peak look like the direct one.
- Attention-based neural network: a model that learns which parts of its input to weigh most heavily.
- Ray tracing: simulating radio propagation by tracing paths off walls and objects in a 3D model.
- Soft labels: training targets expressed as probabilities rather than hard yes/no answers. · level: research-level

<details><summary>Original abstract</summary>

Accurate indoor localization with time-difference-of-arrival (TDoA) requires reliable direct-path detection in each anchor's channel impulse response (CIR). In multipath-rich environments, reflected components can dominate the direct path, causing peak detectors to select a biased arrival. Most non-line-of-sight (NLoS) identification and mitigation approaches treat this as a per-anchor problem and operate on scalar range measurements, leaving cross-anchor structure unexploited. We propose a joint processing approach using an attention-based neural network operating on the full multi-anchor CIR matrix. For each anchor, the network predicts a direct-path placement distribution and a visibility score, which directly parameterize a residual-weighted TDoA framework without requiring hard NLoS exclusion. Supervised by channel-derived soft labels, the model captures spatial features rather than memorizing environment-specific geometry. Evaluations on ray-traced indoor scenes demonstrate that the proposed system achieves $91.96\,\%$ direct-path detection accuracy, $95.68\,\%$ LoS/NLoS classification accuracy, and a $2.33$~m mean localization error, outperforming all evaluated baselines in mean localization error. Furthermore, the model retains strong localization performance in an entirely unseen environment, whereas fingerprinting and range-based baselines degrade substantially.

</details>

## Audio and speech

### [WaveRL: Reinforcement Learning for Expressive Speech Distillation in Large Audio Language Models](https://arxiv.org/abs/2612.18324)
*Tianle Liang, Chong Deng, Yifu Chen et al.* · `cs.SD` · arXiv:2612.18324v1 · relevance 0.15

- **In one sentence**: WaveRL uses waveforms as a shared interface and GRPO reinforcement learning to transfer expressive speech generation from a specialized TTS teacher into large audio language models, without needing matching speech tokens.
- **In plain words**: Large audio language models can understand and answer speech, but the voices they produce often sound less expressive than dedicated text-to-speech systems. This paper proposes a way to teach the audio model to sound more expressive by having a specialized speech model score the audio the model produces, judging the actual sound rather than matching internal codes. The authors report gains on two expressiveness benchmarks for two base models, while keeping general speech understanding largely intact.
- **Why it matters**: Expressiveness is a practical gap in voice assistants, and the approach sidesteps the problem of incompatible speech tokenizers between models. Whether the gains hold beyond the two models and benchmarks tested is not established by the text alone.
- **Background needed**: - Large audio language models (LALMs): AI models that take speech and text in and produce responses, sometimes as speech.
- Text-to-speech (TTS): systems that turn written text into spoken audio.
- Distillation: training a student model to imitate a stronger or specialized teacher model.
- On-policy distillation: the student learns from feedback on its own outputs, not only on fixed examples.
- Speech tokenizer / codebook: the scheme that converts audio into discrete units a model predicts; different models use different schemes, so their outputs do not directly line up.
- Waveform: the raw sound signal, which can be compared across models regardless of internal representation.
- Reinforcement learning with GRPO: the model is adjusted using scores (rewards) on groups of its own sampled answers, favoring better-than-average ones.
- Benchmarks used: VStyle, EchoMind VES, and VoiceBench (the last checks general speech abilities). · level: research-level

<details><summary>Original abstract</summary>

Large Audio Language Models (LALMs) must not only generate semantically correct responses but also produce natural, appropriate, and expressive speech. However, compared with specialized text-to-speech (TTS) models, current LALMs still lag in acoustic expressiveness. Transferring specialized TTS capabilities to LALMs is therefore an important direction for improving speech expressiveness. On-policy distillation (OPD) offers a promising approach to this transfer by leveraging teacher feedback on the student's outputs. However, conventional token-level OPD relies on compatible output representations between teacher and student models. Since LALMs and specialized TTS models often employ different speech tokenizers and codebook structures, directly matching their output distributions is challenging. We propose WaveRL, a reinforcement learning framework that uses waveforms as a common interface to distill expressive speech generation capabilities from specialized TTS models into LALMs without requiring shared speech vocabularies or explicit token alignment. Specifically, WaveRL decodes student-generated speech into waveforms and encodes them using a frozen TTS teacher. Given the response text and target expressive conditions, the teacher computes the candidate speech's conditional log likelihood as an acoustic reward. We combine this reward with semantic rewards and speech quality constraints, and employ Group Relative Policy Optimization (GRPO) to optimize the student policy. Experiments on Fun-Audio-Chat-8B and StepAudio2-mini show relative improvements of 8.4\% and 9.1\% in VStyle Overall, and 5.6\% and 4.4\% in EchoMind VES, respectively, over their respective base models. VoiceBench results further show that WaveRL largely preserves general speech understanding and interaction capabilities while improving speech expressiveness.

</details>

### [Difference in Task Performance on Sparse Speech Representations](https://arxiv.org/abs/2612.18817)
*Wenjie Peng, Chen Chen, Thomas Hain* · `eess.AS` · arXiv:2612.18817v1 · relevance 0.12

- **In one sentence**: The paper trains sparse autoencoders on three self-supervised speech features and analyzes, through the Information Bottleneck lens, how sparsity affects six SUPERB downstream tasks.
- **In plain words**: Modern speech systems learn general-purpose representations of sound that can be reused for many jobs, such as recognizing words, identifying speakers, or detecting emotion. This paper asks how much those jobs depend on how "sparse" the representation is, meaning how many of its internal signals are active at once. The authors compressed three such representations at different sparsity levels and tested them on six tasks.
- **Why it matters**: The findings suggest that no single sparsity level suits every speech task, which bears on the goal of a single universal speech representation. The text does not show how far these results generalize beyond the features and tasks tested, so the scope should be read cautiously.
- **Background needed**: - Self-supervised learning (SSL): a model learns from unlabeled audio, then its internal representations are reused for other tasks.
- SUPERB: a public benchmark that scores speech representations on many downstream tasks.
- Autoencoder: a network that compresses an input into a smaller code and then reconstructs it; sparsity means only a few code units are active at a time.
- Information Bottleneck: a framework that treats good representations as keeping information relevant to the label while discarding irrelevant detail.
- The six tasks: speech enhancement, speaker identification, emotion recognition, phone recognition, automatic speech recognition, and slot filling (extracting structured fields from spoken requests). · level: research-level

<details><summary>Original abstract</summary>

Learning speech representations that are useful for a variety of downstream tasks has received considerable attention, due to the outstanding properties of Self-Supervised Learning (SSL) trained models. Despite advancements in modelling methods, understanding the difference in task performance on representations is limited. Mainly motivated by the no-free-lunch theorem and speech production, this work investigates changes in task performance in sparse speech representations, providing interpretability analysis under the Information Bottleneck (IB) framework. Autoencoders with varying sparsity levels were trained using three SSL features, and evaluated on six tasks of SUPERB: Speech Enhancement (SE), Speaker Identification (SID), Speech Emotion Recognition (SER), Phone Recognition (PR), Automatic Speech Recognition (ASR) and Slot Filling (SF). Experiments show that: 1) different tasks manifest different degrees of sensitivity to the sparsity levels; 2) the optimal sparsity level for task performance varies; 3) the choice of SSL features has a limited impact on most tasks but with an exception of PR; 4) overall PR and ASR require more preservation of relevant information about the labels, while SID and SER demand more compression of irrelevant information, where the input quality can shift this trade-off to some degree. These findings can contribute to the design of a universal sparse speech representation learner.

</details>

## Control systems

### [Parameter-Adaptive Value Function Approximation using Differentiable MPC](https://arxiv.org/abs/2612.18248)
*Riccardo Zuliani, Alberto De Luca, Efe C. Balta et al.* · `eess.SY` · arXiv:2612.18248v1 · relevance 0.12

- **In one sentence**: The paper proposes a training-free way to update an existing terminal value function approximation for MPC when system parameters change, using a sensitivity-based first-order expansion with claimed rigorous guarantees and validation in simulation.
- **In plain words**: Model Predictive Control is a method that plans a robot's or plant's moves over a short window of time and then repeats the plan. Because the window is short, the planner needs a rough estimate of the long-term cost beyond it, and building that estimate is costly and has to be redone whenever the system's settings change. This paper describes a way to adjust an existing estimate to new settings using a first-order correction based on how sensitive the cost is to those settings, without any retraining, and reports simulation checks.
- **Why it matters**: Recomputing long-term cost estimates every time a system changes is a practical bottleneck for controllers that must adapt on the fly. The text does not show how broadly the method applies beyond the two data-driven constructions and simulations it mentions, so its wider significance is unclear.
- **Background needed**: - Model Predictive Control (MPC): at each step, solve a finite-horizon optimization over a short future window and apply only the first action.
- Value function / cost-to-go: the total expected future cost from a given state if one acts optimally afterward.
- Terminal cost: an added cost at the end of the planning window that stands in for the cost beyond it.
- Parametric sensitivity: how much a solution changes when a model parameter changes; a first-order expansion is a linear approximation of that change.
- Differentiable MPC: an MPC formulation whose outputs can be differentiated with respect to its parameters, enabling sensitivity calculations.
- Training-free: the adaptation needs no new learning step; it is a direct calculation. · level: research-level

<details><summary>Original abstract</summary>

Model Predictive Control can be viewed as a finite-horizon, suboptimal approximation of an infinite-horizon optimization problem. A standard way to mitigate the resulting short-sighted behavior is to introduce a terminal cost that approximates the tail of cost-to-go beyond the prediction horizon, thereby capturing the infinite-horizon objective. These value function approximations, however, are expensive to construct and must be recomputed whenever system parameters change. In this paper, we propose a training-free algorithm to efficiently adapt an existing value function approximation to parameter changes with a sensitivity-based first-order expansion. We provide rigorous guarantees for our method and specialize it to two data-driven value function constructions, validating it in simulation.

</details>

### [Resilient Planning of Heterogeneous Robot Teams Under Signal Temporal Logic Specifications](https://arxiv.org/abs/2612.18953)
*Yibo Zhang, Naifu Zhang, Jinting Guan et al.* · `eess.SY` · arXiv:2612.18953v1 · relevance 0.11

- **In one sentence**: A hierarchical framework for heterogeneous robot teams that re-plans task queues by lexicographically minimizing temporal-relaxation metrics under STL specifications, with a CBF-based safety filter handling inter-robot collision avoidance at the execution level.
- **In plain words**: This paper is about coordinating a mixed group of robots during an emergency response, where new tasks can appear, old ones can be cancelled, and every task must happen within strict time windows without the robots colliding. The authors split the problem into two layers: a mission-level planner that reassigns robots' task queues to keep timing windows as intact as possible, and an execution-level path planner that uses a safety filter to keep robots apart. The text reports simulation results that the approach completes a high share of tasks within their time budgets while avoiding collisions.
- **Why it matters**: Emergency response is a setting where plans must change on the fly, and splitting a hard combined problem into layers is a common way to make it tractable. The text gives only simulation results, so its practical value for real deployments is not yet shown.
- **Background needed**: - Heterogeneous robot team: robots with different capabilities working together.
- Task allocation: deciding which robot does which task and in what order.
- Signal temporal logic (STL): a formal language for specifying requirements such as "visit site A between time 5 and 10."
- Temporal relaxation: slightly loosening time windows when a plan cannot meet them exactly.
- Lexicographic minimization: optimizing one priority criterion first, then breaking ties with the next.
- Control barrier function (CBF): a mathematical safety constraint that keeps a system inside a safe region, used here as a filter on motion commands.
- Trajectory optimization: computing a robot's path over time that meets goals and constraints. · level: research-level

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
| AI industry news | 35 | 27 | 5 |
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
| Computational and systems biology | 82 | 79 | 2 |
| Neuroscience | 100 | 96 | 2 |
| Genetics and genomics | 45 | 40 | 2 |
| Cell and molecular biology | 120 | 114 | 2 |
| Immunology and microbiology | 96 | 92 | 2 |
| Cancer biology | 35 | 32 | 2 |
| Ecology and evolution | 78 | 74 | 2 |
| Plant biology | 31 | 25 | 2 |
| Bioengineering and synthetic biology | 34 | 28 | 2 |
| Mathematical biology (arXiv) | 16 | 16 | 2 |
| Epidemiology | 13 | 9 | 2 |
| Infectious diseases | 9 | 6 | 2 |
| Public and global health | 15 | 12 | 2 |
| Psychiatry and neurology | 26 | 24 | 2 |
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
