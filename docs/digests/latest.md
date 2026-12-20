# Research digest · 2026-12-20
<!-- {% raw %} -->

New papers posted from about 2026-12-19 to 2026-12-20 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Gene Regulatory Network Simulations and Benchmarking with GeneSPIDER2](https://www.biorxiv.org/content/10.64898/2026.12.12.773499v1)** (Computational and systems biology): Cells control their activity through networks of genes that switch one another on and off, and scientists often try to reconstruct these networks from measured gene activity. This paper is a step-by-step guide to a software toolkit that creates fake but realistic gene networks and fake measurement data, so that reconstruction methods can be tested where the correct answer is known. The text says the full workflow takes about 2-4 hours for networks of 50-100 genes and can scale to thousands of genes with enough computing power.
- **[A framework for exploiting evolutionary regulatory sequence diversity for large-scale synthetic biology.](https://www.biorxiv.org/content/10.64898/2026.12.18.775146v1)** (Bioengineering and synthetic biology): Engineered genetic circuits often use a small set of on/off switches and control elements that were tested one at a time, and they can behave unpredictably when many are combined. This paper describes a method for finding a wide, varied set of these DNA control elements in related species of yeast-like organisms, filtered so they do not clash with the host or with each other. The authors built a library of 225 promoters and 226 3'UTRs for yeast, tested them, and reported that the resulting gene expression levels spanned about three orders of magnitude.
- **[De novo designed proteins can focus immune response to generate broadly neutralizing antibodies to β-Coronaviruses](https://www.biorxiv.org/content/10.64898/2026.12.17.774659v1)** (Immunology and microbiology): Current COVID vaccines mostly prompt the immune system to target the spike protein's outer regions, which mutate quickly, so new variants can slip past them. This paper describes designed mini-protein "scaffolds" that display a hidden, more stable part of the spike (the S2 hinge region) so the immune system is steered toward it. In rabbits, two of these designs produced antibodies that neutralized several SARS-CoV-2 variants and also SARS-CoV-1 and MERS-CoV in lab pseudovirus tests.</plain>
<parameter name="why">Vaccines that aim at conserved parts of a virus could help against future variants and related coronaviruses, which is the goal of pandemic preparedness. The authors also note that a stabilizing mutation used in current mRNA vaccines lies within one of these conserved epitopes and may reduce breadth, though how much this matters in practice is not established by the text.</plain>
<parameter name="background">- Spike protein: the protein on the coronavirus surface that binds and enters human cells; the S1 part binds the cell, the S2 part drives fusion.
- Epitope: the specific patch on an antigen that an antibody recognizes.
- Immunodominant: regions the immune system tends to respond to most, often the most variable ones.
- Neutralizing antibody: an antibody that blocks a virus from infecting cells.
- Pseudotyped lentiviral assay: a safe lab test using a harmless virus carrying a coronavirus spike on its surface to measure infection blocking.
- Prefusion stabilization (2P, K986P/V987P): mutations that keep spike in its pre-fusion shape, used in mRNA vaccines.
- De novo design: building proteins from scratch with computer tools rather than copying natural ones.
- Results come from rabbit immunizations and lab pseudovirus tests only; no human data are reported in the text.</plain>
<parameter name="difficulty">research-level

## Probability

Nothing notable this time.

## Differential geometry

Nothing notable this time.

## Partial differential equations

Nothing notable this time.

## Harmonic analysis

Nothing notable this time.

## Complex analysis

Nothing notable this time.

## Operator algebras and spectral theory

Nothing notable this time.

## Algebra

Nothing notable this time.

## Representation theory

Nothing notable this time.

## Number theory

Nothing notable this time.

## Algebraic geometry

Nothing notable this time.

## Topology

Nothing notable this time.

## Dynamical systems

Nothing notable this time.

## Combinatorics

Nothing notable this time.

## Numerical analysis

Nothing notable this time.

## Logic and foundations

Nothing notable this time.

## Mathematical physics

Nothing notable this time.

## Optimization and control

Nothing notable this time.

## Statistics theory

Nothing notable this time.

## Statistical methods and applications

Nothing notable this time.

## AI industry news

### [US Senate passes new chip export controls](https://techcrunch.com/2026/12/20/us-senate-passes-new-chip-export-controls/)
*Anthony Ha* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A news item reporting that the US Senate has passed a bill tightening export controls on advanced computer chips, with a possible House vote on Monday.
- **In plain words**: The US Senate has approved a new law that would tighten rules on selling advanced computer chips to other countries. The House of Representatives could vote on the same bill as soon as Monday. The text provided is only a single headline and one sentence, so it does not say what the chips, countries, or rules involved are.
- **Why it matters**: Chips are a core input for AI systems, so rules on who can buy them can affect AI development and trade. The source gives no details, so its wider impact cannot be judged from it alone.
- **Background needed**: - Export controls are government rules that limit selling certain technology to other countries, often for national security reasons.
- The Senate and the House of Representatives are the two chambers of the US Congress; a bill usually needs to pass both, and then be signed into law, to take effect.
- Advanced AI chips, such as high-end processors used to train large AI models, are the kind of hardware these rules typically target.
- This source is very brief, so these points are general context rather than details from the article. · level: introductory

<details><summary>Original abstract</summary>

The House could take up the bill on Monday.

</details>

### [Beyond the bottleneck: Rapid AI prototyping with Model Specializer](https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/)
** · `research.google` · The latest research from Google · relevance 0.07

- **In one sentence**: A short news piece, filed under health and bioscience, introducing "Model Specializer" as a tool for quickly building AI prototypes, but the supplied text is only a title and section label with no body.
- **In plain words**: This is a news item about a tool called Model Specializer, described as a way to make AI prototypes faster. The text provided contains only the title, a category label ("Health & Bioscience"), and a request template, so it does not say what the tool does, how it works, or what results were reached.
- **Why it matters**: The title points to a common bottleneck in AI work, the slow step of turning a general model into a usable tool for a specific job, and the health category suggests a possible medical or life-science use. Beyond that, the text does not establish its importance, so this is a guess based on the title alone.
- **Background needed**: - An AI "model" is a program trained on large amounts of data to make predictions or generate output.
- "Prototyping" means building an early, working version of a product to test an idea.
- "Specializing" a model usually means adapting a general-purpose model to a narrower task, often using extra domain data.
- A "bottleneck" is a step that slows down the whole process.
- The article's full text is needed to judge the claims; the excerpt given is too thin to assess them. · level: intermediate

<details><summary>Original abstract</summary>

Health & Bioscience

</details>

### [From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: A short news item reporting that OpenAI models sped up inference on Etched chips, with one kernel for a model called Kimi-K3 reaching 97% of its estimated performance ceiling after 28 hours of work.
- **In plain words**: The item is about making AI systems answer questions faster on a particular kind of computer chip made by a company called Etched. It says OpenAI's models were used to build and tune a small piece of low-level code, called a kernel, for a model named Kimi-K3. The team reportedly got it to 97% of the speed that was estimated as the upper limit for that hardware.
- **Why it matters**: Speed of inference, meaning how quickly a trained model produces answers, affects cost and responsiveness of AI services. The text is brief and gives no benchmark details, so its broader significance is unclear from this alone.
- **Background needed**: - Inference: running a trained AI model to generate an output, as opposed to training it.
- Chip hardware: specialised processors (such as those from Etched) built for AI workloads; performance depends heavily on how software uses them.
- Kernel: a small, highly optimised program that runs a core computation on the chip.
- Performance ceiling: an estimated maximum speed for a given hardware and task; 97% means the code runs close to that estimate.
- Kimi-K3: the name of an AI model that the kernel was written for.
- The text gives only a headline-style summary; it does not describe methods, baselines, or independent verification. · level: intermediate

<details><summary>Original abstract</summary>

OpenAI models sped up inference on Etched chips. In 28 hours, they built and optimized a Kimi-K3 kernel to reach 97% of its estimated performance ceiling.

</details>

### [Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.07

- **In one sentence**: A news item titled "Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch," but the body text is missing, so only the title can be assessed.
- **In plain words**: The item appears to be about Granite Switch, a version 4.1.2 release, and how it adds to or works alongside large "frontier" AI models. The text itself is not available, so I cannot say what was announced, tested, or found.
- **Why it matters**: Its relevance is unclear because there is no body text to check. It may concern how smaller or specialized models are combined with leading general-purpose AI systems, but that is inferred from the title alone.
- **Background needed**: - Granite: IBM's family of AI language models, as far as I know; the text does not confirm this.
- Frontier models: the most capable, large general-purpose AI systems from leading labs.
- Version number 4.1.2: a minor update to a software release, usually a set of fixes or small additions.
- "Augmenting" usually means adding capabilities to an existing system, such as extra tools or specialized components. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [Meta’s Muse wants to be the voice of your app](https://techcrunch.com/2026/12/17/metas-muse-wants-to-be-the-voice-of-your-app/)
*Russell Brandom* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.05

- **In one sentence**: Meta is making the voice model behind its Muse assistant's spoken interactions available to outside developers, according to a short news item.
- **In plain words**: Meta has a product called Muse that talks with users by voice. The same underlying AI model that handles those spoken conversations can now be used by app builders, so they can add voice features to their own apps. The text is very brief and gives no details on how it works or how well it performs.
- **Why it matters**: It suggests a company opening a voice AI tool to outside developers, which may matter to people building voice-enabled apps and to competition among voice AI providers. The article is too thin to say how significant this is, and it does not describe pricing, access terms, or performance.
- **Background needed**: - Muse: Meta's product name in the article, described as having voice interactions.
- Voice model: an AI system trained to understand and generate spoken language.
- Developers: people who write software; making a model available to them lets them build it into their own apps.
- API access: a way for outside software to send requests to a company's model, usually over the internet.
- The source is a short item with only one sentence of substance, so many details are missing. · level: introductory

<details><summary>Original abstract</summary>

The same model powering Muse's voice interactions is now available to developers.

</details>

## Model architectures and training

Nothing notable this time.

## Machine learning theory

Nothing notable this time.

## Large language models

Nothing notable this time.

## Computer vision

Nothing notable this time.

## Reinforcement learning

Nothing notable this time.

## AI safety and alignment

Nothing notable this time.

## Interpretability

Nothing notable this time.

## AI for mathematics

Nothing notable this time.

## Robotics and embodied AI

Nothing notable this time.

## Security and cryptography

Nothing notable this time.

## Algorithms and complexity

Nothing notable this time.

## Programming languages and formal methods

Nothing notable this time.

## Systems and networking

Nothing notable this time.

## Human-computer interaction

Nothing notable this time.

## Information theory

Nothing notable this time.

## High-energy theory and gravity

Nothing notable this time.

## Statistical physics

Nothing notable this time.

## Condensed matter

Nothing notable this time.

## Particle physics

Nothing notable this time.

## Nuclear physics

Nothing notable this time.

## Quantum information and computing

Nothing notable this time.

## Optics and atomic physics

Nothing notable this time.

## Fluids and plasma

Nothing notable this time.

## Biological physics

Nothing notable this time.

## Climate, atmosphere and Earth

Nothing notable this time.

## Cosmology

Nothing notable this time.

## Galaxies

Nothing notable this time.

## Exoplanets and planetary science

Nothing notable this time.

## High-energy astrophysics

Nothing notable this time.

## Stars and the Sun

Nothing notable this time.

## Chemical physics

Nothing notable this time.

## Materials science

Nothing notable this time.

## Soft matter and polymers

Nothing notable this time.

## AI for chemistry and materials

Nothing notable this time.

## Biochemistry

### [The bioactive form of the herbicide clomazone stabilises a closed yet dynamic architecture in its target enzyme 1-deoxy-D-xylulose 5-phosphate synthase](https://www.biorxiv.org/content/10.64898/2026.12.17.774788v1)
*Liu, Z.; Pandya, M.; Mulholland, N. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.17.774788 v1 · relevance 0.07

- **In one sentence**: Biochemical and structural study showing that the ring-opened form of the herbicide metabolite 5-ketoclomazone binds the substrate-product site of DXP synthase, partially competes with the product, and stabilises a closed but dynamic enzyme conformation, with two conserved arginines implicated in binding.
- **In plain words**: Clomazone is a widely used weed killer that works by blocking a metabolic pathway found in plants and bacteria but not in humans. This paper works out how the active form of the herbicide, after it is broken down inside the plant, sits in and blocks its target enzyme. The authors combined several lab and computer methods and report that the inhibitor occupies the same spot as the enzyme's natural product and holds the enzyme in a closed but still flexible shape.
- **Why it matters**: Understanding exactly how a herbicide blocks its target can guide the design of better weed killers or antibacterial drugs, since the same pathway exists in many bacteria. The text does not report field performance or drug candidates, so the practical reach of these findings is not yet shown.
- **Background needed**: - Herbicides are chemicals that kill unwanted plants, often by blocking one enzyme in a pathway.
- Clomazone is broken down in plants into 5-ketoclomazone, which is thought to be the active inhibitor.
- DXP synthase is an enzyme that makes 1-deoxy-D-xylulose 5-phosphate, an early step in making isoprenoids (compounds plants and bacteria need); humans lack this pathway.
- Enzyme inhibition: a molecule that sits in the enzyme's active site and stops it working; "competitive" means it competes with the natural molecule for the same spot.
- NMR spectroscopy, molecular docking, mutagenesis (changing specific amino acids), and hydrogen-deuterium exchange mass spectrometry are methods for seeing where molecules bind and how flexible protein regions are.
- Arginines are positively charged amino acids that often bind negatively charged groups such as phosphates. · level: research-level

<details><summary>Original abstract</summary>

Clomazone is a widely used agricultural herbicide that targets a pathway present in plants and bacteria but absent from humans. Using a combination of NMR spectroscopy, molecular docking, mutagenesis, and hydrogen-deuterium exchange mass spectrometry, we establish how clomazone's bioactive metabolite, 5-ketoclomazone, binds to and inhibits its target enzyme 1-deoxy-D-xylulose 5-phosphate synthase. Contrasting with previous reports, our results demonstrate that following hydrolysis to a ring-opened form, 5-ketoclomazone binds to the same site as the product 1-deoxy-D-xylulose-5-phosphate and exhibits partial competitive behaviour. NMR-guided docking, corroborated by mutagenesis, reveals that the inhibitor interacts with two highly conserved arginine residues. Mass spectrometry data show that the inhibited enzyme is stabilized in a closed yet dynamic conformational state, in contrast to the product-bound form, in which the active-site loops are open and disordered. Collectively, these data provide mechanistic insight that may guide the development of improved herbicidal or antibacterial agents.

</details>

### [The BRCA2 Tower domain is a nucleation scaffold for RAD51 filament assembly on dsDNA](https://www.biorxiv.org/content/10.64898/2026.12.17.774790v1)
*Ludzia, P.; Ker, D.-S.; Sun, X. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.17.774790 v1 · relevance 0.06

- **In one sentence**: A cryo-EM, crosslinking mass spectrometry and single-molecule study proposing that the BRCA2 DNA-binding region, via its Tower domain, nucleates RAD51 filament assembly on double-stranded DNA as part of replication fork protection.
- **In plain words**: BRCA2 is a protein that helps cells repair broken DNA and protects newly copied DNA from being chopped up. This paper looks at how BRCA2 helps build filaments of another protein, RAD51, which coat DNA. The authors report that a BRCA2 fragment speeds up RAD51 filament assembly, that RAD51 is positioned on the double-stranded part of partly single-stranded DNA, and that a part of BRCA2 called the Tower domain is needed for the filament to fully form on the single-stranded region.
- **Why it matters**: Most of what is known about BRCA2 concerns its role in repair at broken DNA ends, while its role in protecting stalled or replicating forks is less clear; this work suggests a possible mechanism for that second role. It is a laboratory study of purified proteins and DNA, so its relevance to cancer biology or therapy is not shown in the text.
- **Background needed**: - DNA is a double helix; a "single-stranded" region is one strand exposed, and a "double-stranded" region is the intact helix.
- Homologous recombination is a repair pathway that fixes broken DNA using an undamaged copy.
- RAD51 is a protein that forms a filament on DNA and searches for matching sequences.
- BRCA2 is a tumour suppressor; its BRC repeats load RAD51 onto single-stranded DNA in repair.
- Replication fork protection means keeping the DNA at a copying junction from being degraded by nucleases (DNA-cutting enzymes).
- Cryo-EM gives near-atomic 3D structures; crosslinking mass spectrometry maps which parts of proteins sit close together; AlphaFold is an AI tool that predicts protein structures.
- Single-molecule analysis watches individual DNA molecules, often by microscopy. · level: research-level

<details><summary>Original abstract</summary>

The BRCA2 tumour suppressor mediates RAD51 function in DNA double-strand break repair by homologous recombination and protection of nascent DNA from nucleolytic degradation during replication. Although RAD51 loading on ssDNA by the BRC repeats of BRCA2 in recombinational repair is relatively well understood, the role of BRCA2 in replication fork protection remains unclear. Here we show that a BRCA2 protein comprising its DNA-binding domain and adjoined C-terminal sequence (BRCA2DBDC) promotes fast and dynamic RAD51 filament assembly. Cryo-EM structures of BRCA2-loaded filaments reveal targeting of RAD51 to the duplex portion of tailed DNA. Crosslinking mass spectrometry and AlphaFold-guided engineering of the BRCA2DBDC protein identifies its Tower domain as a previously-unrecognised interface for RAD51 filament formation. Single-molecule analysis of BRCA2DBDC-dependent RAD51 loading on a gapped DNA shows subsequent RAD51 occupancy of ssDNA, which is compromised by a Tower domain deletion. Our data suggest that BRCA2 promotes RAD51 filament nucleation on dsDNA as part of its role in replication fork protection.

</details>

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

### [Gene Regulatory Network Simulations and Benchmarking with GeneSPIDER2](https://www.biorxiv.org/content/10.64898/2026.12.12.773499v1)
*Sonnhammer, E. L. L.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.12.773499 v1 · relevance 0.25

- **In one sentence**: This protocol describes GeneSPIDER2, a MATLAB toolbox for simulating synthetic gene regulatory networks and bulk or single-cell expression data, running GRN inference methods on them, and benchmarking the results against known ground-truth networks.
- **In plain words**: Cells control their activity through networks of genes that switch one another on and off, and scientists often try to reconstruct these networks from measured gene activity. This paper is a step-by-step guide to a software toolkit that creates fake but realistic gene networks and fake measurement data, so that reconstruction methods can be tested where the correct answer is known. The text says the full workflow takes about 2-4 hours for networks of 50-100 genes and can scale to thousands of genes with enough computing power.
- **Why it matters**: Reliable ways to check how well network-reconstruction methods work are needed before their results on real biological data can be trusted. The text does not report new findings or comparative results, so its value is as a practical reference for researchers who want to run such tests.
- **Background needed**: - Gene regulatory network (GRN): a map of which genes influence which other genes.
- Gene expression data: measurements of how active each gene is, here in bulk (averaged over many cells) or single-cell form.
- Inference: estimating the network from the measurements, a hard problem with many possible answers.
- Benchmarking: testing a method on data where the true network is known, to measure its accuracy.
- Ground truth: the known, correct network used as the answer key in simulations.
- Perturbation: a deliberate change to a gene or system (such as a knockout) used to see how the network responds.
- MATLAB: a commercial programming environment widely used in engineering and science. · level: intermediate

<details><summary>Original abstract</summary>

Gene regulatory networks (GRNs) represent the complex interactions between genes and their regulatory elements, forming the foundation of cellular function and behavior. Accurate inference of GRNs from gene expression data is a central challenge in systems biology, requiring robust computational methods and rigorous benchmarking approaches. GeneSPIDER2 (Generation and Simulation Package for Informative Data ExploRation, version 2) is a comprehensive MATLAB toolbox designed for GRN simulation, inference, and benchmarking with controlled network and data properties. This protocol provides a detailed guide for using GeneSPIDER2 to generate synthetic gene regulatory networks with realistic topological properties, simulate both bulk and single-cell gene expression data under various perturbation conditions, infer GRNs using multiple computational methods, and benchmark inference performance against ground truth networks. The protocol covers the theoretical foundations of GRN modeling, including the mathematical framework for network stability and data simulation, and practical implementation steps for working with both synthetic and experimental data. This comprehensive approach enables researchers to evaluate GRN inference methods under controlled conditions, understand the impact of network and data properties on inference accuracy, and apply these methods to real biological datasets. The entire workflow can be completed in approximately 2-4 hours for small networks (50-100 genes) and scales to large-scale networks (thousands of genes) with appropriate computational resources.

</details>

### [Reconstructing and Augmenting Nanopore Traces](https://www.biorxiv.org/content/10.64898/2026.12.17.774872v1)
*Charnock, D.; Chau, C. C.; Actis, P. et al.* · `biophysics` · bioRxiv doi:10.64898/2026.12.17.774872 v1 · relevance 0.07

- **In one sentence**: The paper presents a framework that decomposes nanopore ion-current traces into noise, baseline, and event components, reconstructs them from compact representations, and generates augmented synthetic traces with known component-level ground truth.
- **In plain words**: Nanopores are tiny holes that detect molecules by measuring how an electrical current through them changes when something passes through. Training machine-learning tools on these signals needs lots of labelled examples, which are slow and costly to collect, and the raw recordings are very large. This paper describes a way to break each recording into its parts, rebuild it from a compact description, and generate new, realistic versions of it.
- **Why it matters**: Reliable training data is a bottleneck for applying machine learning to nanopore sensing, so a method that makes realistic, labelled synthetic traces and cuts storage needs could be useful. The text reports fidelity checks and a storage reduction of over 99% in a conservative worst-case example, but it does not show how well the synthetic data improves downstream models, so the practical value is not yet established.
- **Background needed**: - Nanopore sensing: measuring an ion current through a nanoscale pore; molecules passing through cause characteristic current dips called events.
- Ion-current time series: a recording of current over time, containing a baseline, noise, and event blips.
- Supervised machine learning: training models on labelled examples; performance depends on how much and how varied the data is.
- Fractional model: a statistical model of noise whose memory is not simply short-range; here it is used to describe the noise.
- Shape vectors: a small set of representative event shapes that can be combined to approximate many events.
- Data augmentation: creating extra synthetic training examples from existing ones.
- Sampling rate (megahertz): the number of measurements per second; higher rates produce very large files. · level: research-level

<details><summary>Original abstract</summary>

Nanopore sensing produces large and complex ion-current time series, with their distinct components utilised across different scientific contexts. Supervised machine learning approaches require large and representative training datasets, as model performance depends strongly on the quantity and diversity of the available data. Acquiring such datasets experimentally is time-consuming, costly, and often challenging, while the adoption of megahertz sampling rates increases storage demands and the resulting recordings lack known component-level ground truth. To address these limitations, we develop a framework for reconstructing and augmenting complete nanopore traces through their constituent components. Across diverse experimental conditions, we demonstrate the operational invertibility of the composite fractional model through high-fidelity noise reconstructions, with independent stochastic realisations providing inherent augmentation, before using these reconstructions to isolate individual baseline contributions. We then show that event populations can be reconstructed using small numbers of representative shape vectors to the point of diminishing returns in reconstruction loss. Subsequent probabilistic modelling of scaling features enables realistic event augmentation, with the resulting populations preserving the characteristic event shapes and scaling-feature distributions of the original populations. Combining these components yields full-trace reconstructions and augmentations that exhibit high fidelity across multi-domain evaluations, while their compact representation reduces storage requirements by more than 99% in a conservative worst-case example. To facilitate adoption, we provide an open-source Python package implementing the generalised and validated pipeline. Overall, the complete framework enables the generation of realistic datasets derived from experimental traces, with known component-level ground truth and quantified fidelity to their source traces, directly supporting machine learning and signal processing applications.

</details>

## Neuroscience

### [Reward-referenced navigational encoding in the mouse subiculum supports adaptive behavior](https://www.biorxiv.org/content/10.64898/2026.12.15.774330v1)
*Wilmerding, L. K.; Bhatia, A.; Malone, Z. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.15.774330 v1 · relevance 0.06

- **In one sentence**: Head-fixed Neuropixels recordings in mice show that subicular neurons (and population codes) track reward-relative rather than track-relative position after an uncued reward shift, with subicular consistency before the shift predicting how well each animal later adapted.
- **In plain words**: Animals must change what they do when the place they get rewarded moves. This study recorded electrical activity from neurons in the subiculum, a brain region that passes signals out of the hippocampus, and in the hippocampal area CA1 that feeds it, before and after the reward location was moved on a familiar track. Mice that adjusted well had many subicular cells that moved their location-sensitive firing along with the reward, while poorly adapting mice lost much of that tuning.
- **Why it matters**: The paper suggests a possible neural measure of how flexibly an animal will adapt, since activity patterns before the change predicted later adaptation. As a single study of mice on a linear track, its reach beyond this setup is not established by the text.
- **Background needed**: - Hippocampus: a brain region that builds maps of location and memory.
- Place cells: neurons that fire when an animal is at a particular spot.
- CA1 and subiculum: CA1 is a hippocampal subregion; the subiculum receives its output and sends signals onward.
- Track-referenced vs reward-referenced coding: firing tied to fixed landmarks on the track versus firing tied to where the reward is.
- Neuropixels: high-density silicon probes that record many neurons at once.
- Head-fixed: the mouse's head is held still while it runs on a track, which allows stable recording.
- Population decoding: estimating position from the combined activity of many neurons. · level: research-level

<details><summary>Original abstract</summary>

Successful behavior requires animals to flexibly adapt to changes in their environment, such as a shift in the location of reward. Such shifts reorganize hippocampal CA1 place cells, with implications for future behavioral and memory performance. The subiculum is one of the principal output regions of the hippocampus and receives a mixture of track-referenced and reward-referenced spatial representations from CA1. However, whether the subiculum simply relays or transforms this information, and whether its representations reflect individual differences in how animals adapt to a new goal, is unknown. We used head-fixed Neuropixels recordings to examine the single-unit and population-level representations in the subiculum and CA1 before and after mice experienced an uncued shift in reward location on an otherwise familiar linear track. In mice that adapted successfully, many subicular units shifted their fields with the reward, and the learned task structure generalized to the new goal location. In mice that adapted poorly, many subicular units lost their spatial tuning, and the remaining code stayed largely anchored to the track. Compared to CA1, the subiculum preserved spatial tuning across the shift in a larger fraction of units and decoded position more accurately, suggesting that it strengthens the reward-relative information it receives. Notably, the consistency of subicular population dynamics prior to the shift predicted how well each animal would adapt. Together, our findings suggest that the subiculum's capacity to generalize hippocampal representations across changing goals may support adaptive behavior, offering a neural measure of future flexibility.

</details>

### [Shark vision reveals how conserved neurons build divergent circuits](https://www.biorxiv.org/content/10.64898/2026.12.16.774491v1)
*Kafetzis, G.; Seifert, M.; Tommasini, D. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.16.774491 v1 · relevance 0.06

- **In one sentence**: Using comparative physiology, pharmacology, transcriptomics and connectomics in catshark retina, the paper argues that shark and mammalian retinas reuse a conserved set of bipolar and other neurons but wire and weight them differently, producing distinct ON and OFF pathway computations.
- **In plain words**: This study looks at the light-sensing layer of the eye in catsharks and compares it with mammal eyes. Both produce similar overall output in dim light, but the researchers found that sharks split the incoming visual signal between their "brighter" and "darker" channels in a different way. The shark retina uses largely the same types of cells as mammals, but arranges and connects them differently, with an ancient rod pathway dominating both channels.
- **Why it matters**: It offers a concrete example of how new kinds of neural processing can emerge from the rewiring and reweighting of an existing cell toolkit, rather than from new cell types. The text does not claim implications beyond vision, so any wider relevance to other brain circuits is something to check in the full paper.
- **Background needed**: - The retina is the light-sensing tissue at the back of the eye, made of layered neuron types.
- Rods are dim-light photoreceptors; cones handle bright light and colour.
- Bipolar cells relay signals from photoreceptors; "ON" cells respond to light increases and "OFF" cells to light decreases.
- Connectomics means mapping the physical wiring between individual neurons; transcriptomics means measuring which genes cells switch on.
- Pharmacology here means using drugs to block specific pathways and see what changes.
- "Conserved" means a structure shared across species through common ancestry. · level: research-level

<details><summary>Original abstract</summary>

How new neural computations arise from deeply conserved cellular building blocks remains a fundamental question in neuroscience. Combining comparative physiology, pharmacology, transcriptomics and connectomics, we examine this question in the retina of catsharks. Despite broadly similar retinal output in dim-light-adapted sharks and mammals, their ON and OFF pathways divide visual information differently. Rather than encoding similar features of opposite polarity, shark OFF pathways encode diverse temporal patterns, whereas ON pathways transmit fast, sensitive but kinetically stereotyped signals across a broad range of spatial scales. These computations are performed by a set of neurons largely shared with mammals, including conventional bipolar cells that receive direct rod input in the absence of cones. However, these neurons are arranged and connected differently in sharks and mammals. An ancient rod bipolar pathway occupies a distinct layer between the ON and OFF territories, reorganising the retinal architecture. This pathway dominates signalling in both channels while apparently suppressing the contributions of parallel pathways. Thus, new neural computations can arise by rearranging, reconnecting and reweighting a deeply conserved repertoire of neurons.

</details>

## Genetics and genomics

### [Allele-resolved maps of imprinted gene regulation in the hypothalamus test the kinship theory across mammals](https://www.biorxiv.org/content/10.64898/2026.12.18.775295v1)
*Ferris, E.; Spotswood, R.; Steinwand, S. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.18.775295 v1 · relevance 0.09

- **In one sentence**: Allele-resolved H3K27ac PLAC-seq contact maps and allelic RNA-seq in hypothalamus of reciprocal hybrid mice test whether imprinted-gene regulatory elements show signatures of relaxed parental conflict predicted by kinship theory, including across mammal lineages.
- **In plain words**: Some genes are switched on from only one parent's copy, a pattern called genomic imprinting. A leading explanation says this arose from a tug-of-war between mother and father genes over how much the offspring should take from the mother, and predicts the tug-of-war should weaken in species where parents share care and are monogamous. The authors mapped which distant DNA regions physically contact imprinted genes in the mouse hypothalamus, a brain region, and checked whether those contacts favour one parental copy.
- **Why it matters**: It tests a long-standing evolutionary theory with molecular data from the brain, rather than only from placenta and growth. The text reports that the regulatory elements show no detectable signature of relaxed conflict, which bears on that theory, though the study's scope (mouse brain, a set of mammal lineages) limits how far the conclusion reaches.
- **Background needed**: - Genomic imprinting: for certain genes, only the copy inherited from one parent is active.
- Kinship theory: an evolutionary idea that imprinting reflects conflict between maternally and paternally inherited genes over offspring investment.
- Promoter and distal regulatory elements: a gene's switch-like DNA regions, including distant ones that loop in to touch the gene's start site.
- PLAC-seq / H3K27ac: lab methods that map which DNA regions physically contact each other and mark active regions.
- Allele-resolved: distinguishing the copy from mother versus father, here using reciprocal hybrid mice.
- Conserved, accelerated elements: DNA segments that are stable across species but evolve faster in certain lineages; used to look for selection changes. · level: research-level

<details><summary>Original abstract</summary>

Kinship theory proposes that genomic imprinting evolved from conflict between maternally and paternally inherited genes over maternal investment, and predicts that genetic monogamy and paternal care, which align the parents' interests, relax selection on imprinted genes. This prediction is largely untested, because imprinting has been measured in few mammals and the brain regulatory elements of imprinted genes are largely unmapped. Here we built allele-resolved maps of promoter contacts (H3K27ac PLAC-seq) from the hypothalamus of reciprocal hybrid mice alongside allelic RNA-seq. The maps link 1,673 distal regions to 145 imprinted genes and identify 790 contacts at 77 of them that favour one parental allele, 84% toward the expressed allele. Contacts favoured the expressed parental allele for 108 of 145 imprinted genes (74%), and genes with significant parental contact bias were almost all imprinted (72% versus 0.5% of other genes). Such bias was largely confined to known imprinted domains, apart from one new candidate, Col22a1. Across mammals, conserved elements accelerated in lineages with genetic monogamy, paternal care or pair bonds were not concentrated at imprinted-gene contacts, even in the lineages with the strongest evidence for these traits. These regulatory elements therefore carry no detectable signature of relaxed parental conflict.

</details>

### [The development-specific genetic regulatory effects in chickens](https://www.biorxiv.org/content/10.64898/2026.12.16.774511v1)
*An, B.; Zheng, J.; Yang, Z. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.16.774511 v1 · relevance 0.07

- **In one sentence**: Chicken-dGTEx maps how genetic variants control gene expression across 16 tissues at three postnatal stages in commercial broilers, with a single-nucleus atlas and links to metabolite and complex-trait GWAS.
- **In plain words**: Scientists studied how inherited DNA differences change the activity of genes in chickens, and whether those effects change as the birds grow. They built a large dataset from 942 commercial broiler chickens, sampling 16 body tissues at days 1, 20 and 40 after hatching, plus a map of about 862,000 individual cells. The authors report that the genetic effects on gene activity vary strongly by tissue, sex and age.
- **Why it matters**: Commercial chicken breeding has changed quickly through selection, so a resource that links early-life gene regulation to traits later in life may help breeders and researchers. The text also suggests some findings may bear on how gene regulation is conserved across vertebrates, though the strength of that comparison is not described in detail here.
- **Background needed**: - Gene expression: how much a gene is switched on, measured here by RNA sequencing.
- Genetic regulation (eQTL-type effects): DNA variants that change how strongly nearby genes are expressed.
- Whole-genome sequencing: reading the full genome of each animal so variants can be matched to expression data.
- Single-nucleus transcriptomics: measuring gene activity in individual cell nuclei to identify cell types.
- GWAS (genome-wide association study): finding genetic variants statistically linked to a trait, such as metabolite levels or growth.
- Artificial selection: breeding animals for chosen traits, here modern broilers compared with indigenous chickens. · level: research-level

<details><summary>Original abstract</summary>

How the regulatory effects of genomic variants shift across development to influence complex and adaptive traits remains poorly understood. Here, we present Chicken developmental Genotype-Tissue Expression (Chicken-dGTEx) project, an integrative resource comprising 14,659 RNA-seq datasets and matched whole-genome sequencing from 942 commercial broilers across 16 primary tissues, three postnatal stages (days 1, 20, and 40), and balanced sexes, complemented by a single-nucleus transcriptomic atlas of 861,863 nuclei spanning 84 cell types. We uncover extensive developmental dynamics in genetic regulation of gene expression characterized by pronounced tissue, and sex specificity. Integrating these regulatory effects with genome-wide associations for 1,496 metabolites and 60 complex traits links early developmental regulation to phenotypic variation later in life. Comparisons with indigenous chicken populations further implicate development-dependent regulatory variants in the effects of intensive artificial selection during modern broiler breeding, while cross-species analyses suggest conserved vertebrate regulatory mechanisms. Together, Chicken-dGTEx provides a valuable resource for investigating developmental genetic regulation, complex traits, and artificial selection, and comparative biology.

</details>

## Cell and molecular biology

### [A divergent TATA box-binding protein is essential for protein coding gene transcription in Toxoplasma gondii](https://www.biorxiv.org/content/10.64898/2026.12.17.774738v1)
*Beauchamp, O. H.; Loto, S.; Sevigny, J. et al.* · `molecular biology` · bioRxiv doi:10.64898/2026.12.17.774738 v1 · relevance 0.12

- **In one sentence**: In the parasite Toxoplasma gondii, three divergent TATA-box-binding protein homologs are reported, with knockdown of TgTBP1 halting replication and broadly reducing expression of nuclear protein-coding genes, while TgTBP3 is predicted to lack DNA-binding ability.
- **In plain words**: Toxoplasma is a parasite that can infect many animals, including people, and survive in them for life. This study looks at how the parasite switches its genes on, focusing on a protein that normally helps position the cell's gene-reading machinery at the start of genes. The researchers found the parasite has three versions of this protein, and when they reduced one of them, TgTBP1, the parasite stopped dividing quickly and many genes became less active.
- **Why it matters**: Toxoplasma does not appear to use the classic TATA-box signal that most eukaryotes use to start gene reading, so this work touches on a basic gap in how these parasites control their genes. It may matter for understanding parasite survival and for future drug targets, though the text does not test either point directly.
- **Background needed**: - Gene transcription: the first step of gene expression, where a cell copies a gene's DNA into RNA.
- Promoter: the DNA region just before a gene where the copying machinery binds to start work.
- TATA box: a short DNA sequence that many organisms use as a landing signal for transcription; Toxoplasma lacks it.
- TATA-binding protein (TBP): a protein that recognizes and helps assemble the transcription machinery at promoters.
- Nucleosome: a spool of DNA wrapped around proteins; the +1 nucleosome sits just downstream of the start site.
- Knockdown: reducing a gene's output, here in an inducible way, to see what happens when the protein is lacking.
- Endodyogeny: the parasite's internal budding mode of division, producing two daughter cells inside the mother.
- Apicomplexan: a group of single-celled parasites that includes Toxoplasma and malaria parasites. · level: research-level

<details><summary>Original abstract</summary>

Toxoplasma gondii is a globally prevalent apicomplexan parasite capable of establishing lifelong infection in a broad range of hosts. Persistence and maintenance of infection of the parasite is highly dependent on dynamic regulation of gene expression between developmental stages. While significant advances have been made in understanding how epigenetic and DNA-binding transcriptional regulators modulate gene expression in Toxoplasma, the mechanisms governing transcriptional initiation remain poorly defined. Unlike canonical eukaryotic systems, Toxoplasma lacks classical promoter elements such as the TATA box, with transcriptional start sites embedded within the +1 nucleosome, raising fundamental questions about how basal transcription machinery recognizes promoters and recruits RNA Polymerases. Here, we report that Toxoplasma encodes three essential TATA-Binding Protein (TBP) homologs, TgTBP1-TgTBP3, each exhibiting divergent structural features, including a TBP-like protein (TgTBP3) predicted to lack DNA binding capability. Inducible knockdown of one of these homologs, TgTBP1, results in rapid cessation of parasite replication, severe defects in endodyogeny, and rapid widespread transcriptional dysregulation, demonstrated by significant downregulation of nuclear-encoded protein coding genes. Together, these findings establish TgTBP1 as the sole TBP regulator of protein-coding gene expression in Toxoplasma and highlight a critical gap in our understanding of transcriptional initiation in apicomplexan parasites.

</details>

### [Levels of BMP Within the Early Foregut Determine Subsequent Organ Domain Competence](https://www.biorxiv.org/content/10.64898/2026.12.16.773031v1)
*Le Suer, J. A.; Rankin, S. A.; Bawa, P. S. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.16.773031 v1 · relevance 0.12

- **In one sentence**: Using human iPSC-derived endoderm and a statistical design-of-experiments approach, the authors report that discrete low levels of BMP signaling in the early foregut set up later lung competence, while stronger BMP inhibition shifts patterning toward anterior pharyngeal pouch fates.
- **In plain words**: The paper asks how the developing gut tube, the embryonic tissue that later becomes organs like the lungs and throat structures, decides which organ it will become. Researchers grew human stem cells into gut-like tissue while varying the strength of signals such as BMP and TGF-beta, using a structured statistical plan to test combinations. They found that small, specific amounts of BMP signaling early on were needed for the tissue to later form lung, and that blocking BMP more strongly pushed it toward front-of-the-throat structures instead.
- **Why it matters**: It shows that the dose of a single signal, not just its presence, can determine which organ a tissue later becomes, which may help make lab-grown lung and airway tissue more realistic. The text also says the dose-dependent pattern was seen in frog, mouse, and human models, but the summary here relies only on the abstract, so the strength of that cross-species evidence is not something I can judge.
- **Background needed**: - Endoderm: the innermost embryonic cell layer that forms the gut tube and its organs, including the lungs.
- Foregut: the front part of the gut tube; it gives rise to the lungs, esophagus, and pharyngeal (throat) pouches.
- BMP and TGF-beta: signaling proteins that cells use to receive instructions from neighboring cells; they act in graded amounts.
- Signaling gradient / dose-dependence: the idea that the same signal can produce different outcomes depending on how much of it a cell receives.
- Induced pluripotent stem cells (iPSCs): adult cells reprogrammed to an embryonic-like state, which can be guided to form many cell types in a dish.
- Design of experiment (DOE): a statistical method for testing several factors and their combinations efficiently.
- Competence: the ability of a tissue to respond to later signals and form a particular organ.
- Xenopus: a frog species widely used in developmental biology studies. · level: research-level

<details><summary>Original abstract</summary>

Growth factor-mediated tissue interactions and gradients pattern the endoderm to induce cell type- and location-specific lineage commitment in the developing gut tube. During early foregut patterning, tightly controlled dynamic, temporal and spatial regulation of evolutionarily conserved signaling pathways such as BMP, Wnt, FGF, and RA is essential in specifying unique organ domains. The directed differentiation of pluripotent stem cells (PSCs) has proven to be a useful model to elucidate the signaling required for proper endoderm patterning. Here we leverage this approach using human induced pluripotent stem cells (hiPSCs) paired with the systematic statistical methodology of multifactorial design of experiment (DOE) to investigate the roles of BMP and TGF-{beta} signaling on early foregut patterning. We find that discrete low levels of BMP signaling in the early foregut are critical for subsequent lung competence and that increasing BMP inhibition patterns the foregut towards more anterior pharyngeal pouch organ domains at the expense of lung. Precise levels of BMP signaling during early foregut patterning dictate later organ competence across Xenopus, murine, and human models of endoderm development. This data highlights the importance of dose-dependent effects of signaling pathways on cell fate decisions and demonstrates how precise modulation of signals increases the developmental relevance of iPSC directed differentiations.

</details>

## Immunology and microbiology

### [De novo designed proteins can focus immune response to generate broadly neutralizing antibodies to β-Coronaviruses](https://www.biorxiv.org/content/10.64898/2026.12.17.774659v1)
*Sasidharan, S.; Sokhanran, P.; Hsueh, S. C. C. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.17.774659 v1 · relevance 0.17

- **In one sentence**: Computationally designed scaffold proteins displaying two conserved, transiently exposed epitopes in the SARS-CoV-2 spike S2 hinge region elicited cross-neutralizing antibodies in rabbits against several beta-coronaviruses in pseudovirus assays.
- **In plain words**: Current COVID vaccines mostly prompt the immune system to target the spike protein's outer regions, which mutate quickly, so new variants can slip past them. This paper describes designed mini-protein "scaffolds" that display a hidden, more stable part of the spike (the S2 hinge region) so the immune system is steered toward it. In rabbits, two of these designs produced antibodies that neutralized several SARS-CoV-2 variants and also SARS-CoV-1 and MERS-CoV in lab pseudovirus tests.</plain>
<parameter name="why">Vaccines that aim at conserved parts of a virus could help against future variants and related coronaviruses, which is the goal of pandemic preparedness. The authors also note that a stabilizing mutation used in current mRNA vaccines lies within one of these conserved epitopes and may reduce breadth, though how much this matters in practice is not established by the text.</plain>
<parameter name="background">- Spike protein: the protein on the coronavirus surface that binds and enters human cells; the S1 part binds the cell, the S2 part drives fusion.
- Epitope: the specific patch on an antigen that an antibody recognizes.
- Immunodominant: regions the immune system tends to respond to most, often the most variable ones.
- Neutralizing antibody: an antibody that blocks a virus from infecting cells.
- Pseudotyped lentiviral assay: a safe lab test using a harmless virus carrying a coronavirus spike on its surface to measure infection blocking.
- Prefusion stabilization (2P, K986P/V987P): mutations that keep spike in its pre-fusion shape, used in mRNA vaccines.
- De novo design: building proteins from scratch with computer tools rather than copying natural ones.
- Results come from rabbit immunizations and lab pseudovirus tests only; no human data are reported in the text.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The ongoing emergence of new viral strains underscores the need for pandemic preparedness and prevention. However, current SARS-CoV-2 vaccines generate immune responses largely toward immunodominant yet variable spike regions, limiting cross-variant breadth and allowing for antigenic escape. An alternative strategy is to redirect immune responses toward conserved, functionally important spike regions, enabling pan-{beta}-coronavirus protection. Toward this goal, we developed AI-Engineered Grafted Immunogen Scaffolds (AEGIS): de novo-designed proteins presenting native conformations of two functionally important, transiently accessible, discontiguous epitopes within the highly conserved S2 subunit hinge region. Rabbit immunizations with two designed constructs elicited broadly reactive antibodies that neutralized SARS-CoV-2 lineages, SARS-CoV-1 and MERS-CoV in pseudotyped lentiviral assays. Notably, prefusion-stabilizing 2P substitutions (K986P/V987P) used in mRNA vaccines map to one of these conserved epitopes, potentially diminishing antibody response breadth. These findings demonstrate that computationally designed, epitope-focused immunogens can redirect immune response towards conserved spike regions and elicit broad neutralization across divergent {beta}-coronaviruses.

</details>

### [XFG-directed COVID-19 mRNA vaccination boosts serum neutralization of all currently dominant SARS-CoV-2 variants](https://www.biorxiv.org/content/10.64898/2026.12.17.774859v1)
*Silva, A. K.; Daniel, K.; Hong, H. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.17.774859 v1 · relevance 0.11

- **In one sentence**: A serum neutralization study of 17 US adults finds that an XFG-targeted mRNA COVID-19 booster raised neutralizing antibody titers against all tested dominant SARS-CoV-2 variants, with limited back-boosting against the ancestral strain, which suggests reduced ancestral immune imprinting.
- **In plain words**: This paper asks whether an updated COVID-19 mRNA vaccine aimed at the XFG version of the virus still helps the immune system fight the mix of virus variants circulating now. The researchers drew blood serum from 17 adults in the United States and measured how well its antibodies blocked many variants in the lab. They report that the booster raised blocking activity against all the variants tested, most strongly against the newer XFG-related and JN.1-family variants and less strongly against the more distant BA.3.2.2.
- **Why it matters**: Vaccine updates are chosen months before the virus mix shifts, so checking whether one target strain covers the variants in circulation matters for public health decisions. The finding that the booster did not mainly re-stimulate responses to the original strain may bear on "immune imprinting," where early infection or vaccination history shapes later responses; the text does not establish how this translates to real-world protection.
- **Background needed**: - mRNA vaccines teach cells to make a viral spike protein, prompting antibodies.
- Serum neutralization assays measure how well antibodies in blood stop a virus from infecting cells in a lab dish; higher titers mean more blocking.
- A "geometric mean titer" (GMT) is an average of such measurements on a multiplicative scale; "fold-change" is how much the level rose after the booster.
- SARS-CoV-2 variants are named by lineage (e.g., XFG, JN.1, BA.3.2.2); "sublineages" are branches of these families.
- "Immune imprinting" means that an immune system's first exposure shapes how it responds to later, different versions of the virus.
- "Back-boosting" means a vaccine raising antibodies against an older strain the person was first exposed to.
- The study is a small sample (17 adults) and reports lab measurements, not clinical outcomes. · level: research-level

<details><summary>Original abstract</summary>

In August 2026, the U.S. Food and Drug Administration approved updated mRNA COVID-19 vaccines targeting the XFG strain of SARS-CoV-2, the sublineage that was most dominant several months prior (XFG MV). However, current reported human infections are now explained by a dynamic mixture of dominant SARS-CoV-2 variants, including XFG subvariants ST.1, SW.2.1, and TA.1; NB.1.8.1 sublineages, most notably PQ.16.1.1; the XFJ-derived subvariant RW.1.1; and the saltatory JN.1 subvariant PJ.2.1; all competing against earlier variants, including the highly divergent BA.3.2.2. It is essential to understand the extent to which XFG MVs boost immune responses against all currently dominant variants. Since immune imprinting shapes variant-specific immune responses against SARS-CoV-2, it is also important to determine how effectively XFG MVs mitigate ancestral imprinting. Here, we measured XFG-MV34 elicited neutralizing titers against all dominant circulating variants and historical variants, using serum samples collected from 17 adults in the United States. We found that XFG MV boosters elicited increased neutralizing titers against all tested variants, with substantial on-target boosts against all tested XFG subvariants and other JN.1 subvariants (fold-change range [7.7x, 15.3x], post-boost geometric mean titer (GMT) range [3,887, 12,385]) and more modestly against BA.3.2.2 (fold-change 2.8x, post-boost GMT 893). We observed limited back-boosting against the ancestral strain, suggesting that XFG MVs mitigate ancestral immune imprinting. Altogether, our findings show that a XFG MV booster elicits increased neutralizing antibodies against all currently circulating dominant SARS-CoV-2 variants.

</details>

## Cancer biology

### [Organoid-learned inference of microenvironment states reveals niche-directed therapeutic vulnerabilities](https://www.biorxiv.org/content/10.64898/2026.12.12.773424v1)
*Adnan-Awad, S.; Buchanan, A.; Bhalla, R. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.12.773424 v1 · relevance 0.10

- **In one sentence**: The paper builds patient-derived human bone marrow "chimeroids" to link blood-cancer cell gene activity to the surrounding niche, trains a model (OLiMPUS) to infer niche states from blood-cell transcription alone, and tests two niche-directed drug targets in myeloma and secondary AML.
- **In plain words**: Blood cancers grow inside bone marrow, and the surrounding tissue ("niche") can help them resist treatment, but routine patient tests rarely measure that tissue. The authors grew lab models of human bone marrow engrafted with patient cells, measured both the cancer cells and their surroundings, and built a model that estimates those surrounding states from the cancer cells' gene activity alone. They then tested two drug targets suggested by this approach, and report that blocking them slowed the growth of malignant cells in the lab.
- **Why it matters**: If the approach holds up, it could let researchers estimate tumour-surrounding signals in existing patient datasets that lack direct tissue measurements, which may point to treatable vulnerabilities. The text does not show clinical use, and the validation described is preclinical, so its translational value is still unclear.
- **Background needed**: - Bone marrow niche: the supporting cells and signals around blood cells that can shape cancer behaviour and drug response.
- Single-cell sequencing: measuring gene activity in individual cells, showing which genes are switched on.
- Transcription: the copying of genes into RNA; gene activity levels are read as a proxy for what cells are doing.
- Organoid / chimeroid: a lab-grown miniature tissue model; here, human bone marrow tissue engrafted with patient cells.
- Myelofibrosis, secondary AML, multiple myeloma: blood cancers arising in bone marrow; the first two involve scarring and leukaemia respectively, the third is a plasma-cell cancer.
- Imputation: estimating unmeasured quantities from related measured data.
- Prostaglandin / COX-2 and activin signalling: chemical messaging pathways inflammation and tissue growth; the paper tests inhibitors of these.
- Mast cells: immune cells involved in inflammation and tissue remodelling. · level: research-level

<details><summary>Original abstract</summary>

The tumour microenvironment shapes cancer progression and therapeutic resistance yet remains poorly captured in conventional patient profiling. Here, we establish patient-engrafted human bone marrow chimeroids as an experimental reference linking haematopoietic transcription to disease-associated niche states. Paired single-cell sequencing across four blood cancers reveals distinct remodelling programmes, including divergent fibro-inflammatory responses in myelofibrosis and secondary acute myeloid leukaemia (sAML). We develop OLiMPUS (Organoid-Learned iMPUtation of niche States), a model that imputes experimentally defined niche programmes from haematopoietic transcription alone. In independent patient datasets lacking direct niche measurements, OLiMPUS recovers selected disease-associated programmes, including a mast-associated state across myeloma progression without directly sampled mast cells. We validate two niche-directed targets: cyclooxygenase-2/prostaglandin signalling in multiple myeloma and activin-associated signalling in sAML, demonstrating that pharmacological inhibition reduces malignant-cell growth. Together, we establish a framework to infer unmeasured niche states from organoid-learned relationships and functionally interrogate therapeutic vulnerabilities in a patient-relevant preclinical model.

</details>

### [Chromosomal instability and genomic evolution in gastrointestinal stromal tumors](https://www.biorxiv.org/content/10.64898/2026.12.17.774758v1)
*Gomez-Peregrina, D.; Aguirre-Carrillo, J. A.; Arbones, M. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.17.774758 v1 · relevance 0.08

- **In one sentence**: A multi-omic study of 148 gastrointestinal stromal tumor biopsies that links chromosomal instability and a loss-dominant, whole-genome-duplication-based progression model to worse outcomes and tyrosine kinase inhibitor exposure.
- **In plain words**: This paper looks at gastrointestinal stromal tumors, a rare cancer of the gut, and asks how their chromosomes change as the disease advances. The authors examined 148 tumor samples with linked clinical data and found many large-scale chromosome changes that were tied to poorer patient outcomes. They also report that tumors often lose chunks of genetic material and then double their whole genome, with further chromosome damage afterward, and that cells in lab experiments kept shuffling their chromosomes.
- **Why it matters**: Most gut-tumor research focuses on single gene mutations, so showing that ongoing chromosome instability also drives this cancer's evolution is a useful addition. The text does not show whether this would change treatment, and its relevance beyond this tumor type is not established.
- **Background needed**: - Chromosomal instability (CIN): a tendency of cells to gain or lose whole chromosomes or chromosome pieces during division, which lets tumors evolve.
- KIT / PDGFRA: growth-signal genes whose mutated proteins drive gastrointestinal stromal tumors; tumors depend on them.
- Tyrosine kinase inhibitors (TKIs): drugs that block these overactive growth signals.
- Loss of heterozygosity (LOH): losing one of the two copies of a chromosome region, leaving only one copy.
- Whole genome duplication (WGD): the cell doubles its entire set of chromosomes at once.
- Chromothripsis: a catastrophic event where one chromosome shatters and reassembles in a scrambled way.
- Multi-omic: combining several layers of molecular data, such as DNA and RNA measurements. · level: research-level

<details><summary>Original abstract</summary>

Chromosomal instability (CIN) fuels cancer evolution, but its role in oncogene-driven tumors with relatively simple genomes remains poorly understood. Gastrointestinal stromal tumor (GIST) is defined by KIT or PDGFRA dependency, low mutational burden and relatively simple karyotypes. In a clinically annotated multi-omic cohort of 148 biopsies spanning the entire spectrum of GIST clinical evolution, we uncovered pervasive chromosomal alterations associated with impaired patient outcomes. Initial near-diploid tumors accumulated loss of heterozygosity (LOH) prior to whole genome duplication (WGD), which was followed by additional numerical and structural alterations, including chromothripsis, while preserving pre-WGD LOH architecture, resulting in a distinctive loss-dominant cytogenetic model of tumor progression. Single-cell clonal evolution experiments and mitotic phenotyping demonstrated ongoing CIN and rapid karyotypic diversification, while paired biopsies suggested CIN-mediated evolution under tyrosine kinase inhibitor exposure in a subset of cases. Together, these findings establish CIN as a complementary evolutionary force alongside KIT/PDGFRA dependence.

</details>

## Ecology and evolution

### [Delayed recovery of microscopic biodiversity compared to macroscopic biodiversity in restored seagrass meadow sediments](https://www.biorxiv.org/content/10.64898/2026.12.15.771850v1)
*Kesy, K.; Schuster, J.; Lattuada, M. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.15.771850 v1 · relevance 0.10

- **In one sentence**: Field study tracking how sediment prokaryotes and microbial eukaryotes versus macrofauna recover over 1-72 months after eelgrass (Zostera marina) transplantation in the German Baltic Sea, with a Swedish reference site.
- **In plain words**: Seagrass meadows are underwater grass beds that are shrinking worldwide, and restoration projects often replant them. This study followed replanted patches on the seafloor in the Baltic Sea and found that the grass and the visible animals living in the sediment came back fairly well, while the bacteria and other microbes in the mud lagged far behind. Even after six years at a reference site, the microbial communities still looked more like bare sand than like natural meadows.
- **Why it matters**: Restoration is usually judged by plants and large animals, so if the invisible microbial part of the seabed recovers much more slowly, projects may be declaring success too early for the functions those microbes support, such as nutrient cycling. The text suggests the slow step is the gradual buildup of organic matter and detritus, but this is an inference from the study, not a tested mechanism.
- **Background needed**: - Seagrass: flowering marine plants that form meadows on soft seabeds and store carbon and shelter wildlife.
- Transplanting shoots: replanting pieces of seagrass from a healthy donor meadow onto bare sediment.
- Macrozoobenthos: larger animals living on or in the seafloor, such as worms, snails and crustaceans.
- Prokaryotes and microbial eukaryotes: bacteria and archaea, plus single-celled organisms with nuclei; identified by sequencing their ribosomal RNA marker genes (16S and 18S).
- Obligate anaerobes and methanogens: microbes that live without oxygen; methanogens produce methane.
- Functional prediction: inferring what microbes likely do from which groups are present, not measuring their activity directly.
- Sites were compared against both donor meadows and bare control sediments. · level: intermediate

<details><summary>Original abstract</summary>

Seagrass meadows are unique habitats and biodiversity hotspots, providing coastal protection and carbon sequestration potential worldwide. However, seagrass coverage is declining, and attempts to restore lost meadows have achieved variable results. A key goal of restoration efforts is the return of biodiversity and its associated ecosystem services. Microbial biodiversity, such as sediment bacteria, archaea and microbial eukaryotes, drive key ecosystem functions in nutrient transformation and biogeochemical cycles, yet are rarely considered in restoration projects, which have largely focused on macroscopic biodiversity. We followed the development of Zostera marina meadow sediment microbiota and macrozoobenthos composition 1-2, 3, 12, and 24 months after transplanting shoots at three newly planted and bare control sites in the German Baltic Sea. A reference restoration site on the Swedish West coast was additionally sampled for microbiota diversity 72 months after transplantation. Microbial community composition and diversity was assessed using 16S and 18S rRNA gene amplicon sequencing, further allowing prediction of microbial functional traits. Seagrass establishment was successful, but showed location-specific constrains. Sites reached shoot densities of 47% - 73% of donor meadow densities within 12-24 months. While macrozoobenthos richness and composition recovered up to 85% within 24 months, prokaryotic communities only recovered up to 28% in planted sediments and remained more similar to bare sediments than donor meadows; this pattern was corroborated even after 72 months at the Swedish site. Natural meadows featured higher abundances of clades comprising obligate anaerobe, potentially fermentative sugar-degrading heterotrophs and putative methanogens. This suggests that plant influence on sediment microbiota remains limited in a two- to six-year time frame despite dense seagrass establishment. Rather, microbial recovery is likely driven by the gradual accumulation of organic matter and detritus, suggesting that sediment microbial communities and their associated ecosystem functions may require longer recovery times than eelgrass shoot density and macrofaunal communities.

</details>

### [Alignment-free, multimodal phylogenetic reconstruction with hyperdimensional computing](https://www.biorxiv.org/content/10.64898/2026.12.18.775214v1)
*Vigil-Vasquez, C.; Stock, M.; Devos, D. P.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.18.775214 v1 · relevance 0.09

- **In one sentence**: PhyloHD is an alignment-free hyperdimensional-computing framework that builds phylogenetic trees from combined small-subunit rRNA, large-subunit rRNA and ribosomal protein data, and reports how vector size and architecture affect reconstruction quality.
- **In plain words**: Evolutionary family trees are usually built by lining up gene sequences from different organisms, which is hard to do when the data types differ. This paper tests a different approach: it turns ribosomal RNA and ribosomal protein data into very long random-looking vectors that can be combined and compared directly. The authors report that these trees broadly match trees from standard alignment methods, and that combining the components often gives a more consistent picture than any single one alone.
- **Why it matters**: It offers a way to jointly analyze different kinds of molecular data without marker-by-marker alignment, which could matter for building trees from more heterogeneous biological information. The text presents this as a proof of concept on ribosomal components; how well it generalizes to other data types is stated as a possibility, not shown.
- **Background needed**: - Phylogenetic tree: a diagram of how organisms are related by descent from common ancestors.
- Ribosome: the cell's protein-making machinery, built from RNA and proteins; its parts are found in all life, so they are used to compare organisms.
- Multiple sequence alignment: lining up gene sequences position by position; standard step in most tree-building.
- Alignment-free: comparing sequences without that lining-up step.
- Hyperdimensional computing: representing data as very high-dimensional vectors (long lists of numbers) that can be added, combined and compared with simple operations.
- Branch support / topology: how confident the tree's branching pattern is, and the overall shape of the branching.
- Three domains of life: Bacteria, Archaea and Eukaryota. · level: research-level

<details><summary>Original abstract</summary>

Phylogenetic trees describe evolutionary relationships between organisms and support research across biology. Most trees are inferred by aligning one or more molecular markers between organisms. Organisms, however, contain evolutionary information distributed across molecular components that differ in sequence type, structure and function, each differing in evolutionary speed and mode. Combining these components usually requires marker-specific preprocessing and a common correspondence among them, which limits the joint analysis of heterogeneous data. Hyperdimensional computing offers an alternative by representing different data types as high-dimensional vectors that can be combined and compared using a common set of operations. Whether this representation can preserve phylogenetic signal while integrating distinct molecular markers has remained unknown. Here we show that PhyloHD, an alignment-free framework based on hyperdimensional computing, reconstructs phylogenetic trees from unified representations of small-subunit rRNA, large-subunit rRNA and ribosomal proteins. Single-marker reconstructions closely reproduced the broad topology of alignment-based trees. Combining ribosomal components generally increased taxonomic congruence relative to individual components and alignment-based rRNA references, while integrated trees occupied interpretable positions relative to their component trees in phylogenetic tree space. Reconstruction quality and branch support increased with hypervector size, and differences among vector architectures were greatest at low dimensionality, consistent with their expected information capacity. Using this approach, we reconstruct, to our knowledge, the first-of-its-kind pan-ribosomal Tree of Life, recovering the three domains as distinct groups, an association between Archaea and Eukaryota, and monophyly in major bacterial phyla, in a three-domain topology. Because the shared representation is not restricted to ribosomal sequences, PhyloHD provides a route for incorporating other data types and levels of biological organization into system-level phylogenetics.

</details>

## Plant biology

### [Transcriptomic Insights into the Response of Eucalyptus occidentalis to Exogenous Gibberellin Application](https://www.biorxiv.org/content/10.64898/2026.12.10.768450v1)
*Bidadi, H.; Chamani Mohases, F.; Barzegar Touchahi, F. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.10.768450 v1 · relevance 0.04

- **In one sentence**: RNA sequencing of Eucalyptus occidentalis seedlings treated with gibberellic acid (GA) or the gibberellin-blocking compound paclobutrazol (PAC) maps the transcriptional changes in hormone signaling, stress-related, and secondary metabolism genes.
- **In plain words**: Plant growth is steered by chemical messengers called hormones, and this study asks how a eucalyptus species responds at the gene level when the level of one hormone, gibberellin, is raised or lowered. The researchers treated seedlings with a gibberellin-like compound or with a chemical that blocks gibberellin production, then measured which genes switched up or down. GA caused a broader set of gene changes than PAC, with shared drops in photosynthesis genes and shifts in genes linked to other hormones, defense, and plant chemical production.
- **Why it matters**: Woody plants such as eucalyptus are less studied than crop plants, and this work gives a first transcriptomic map for this species. The candidate genes it flags, including those tied to hormone crosstalk and to compounds like phenylpropanoids, may help future work on how hormones relate to the production of useful secondary metabolites; the text itself presents these as candidates for further study rather than established links.</why>
<parameter name="background">- Gibberellins (GA) are plant hormones that promote stem and leaf growth.
- Paclobutrazol (PAC) is a chemical that slows gibberellin production, so it works as the opposite treatment.
- Transcriptomics means measuring which genes are active (transcribed into RNA) under a given condition; RNA sequencing is the usual method.
- Differential expression means a gene is found at noticeably higher or lower levels than in untreated controls.
- Hormonal crosstalk is how different hormones influence one another's signaling.
- Gene Ontology and KEGG are databases used to group genes by function and by biochemical pathway.
- Secondary metabolites are non-essential compounds (such as those in phenylpropanoid pathways) that plants use for defense and interaction with the environment.
- Brassinosteroids, abscisic acid, and MAPK signaling are other hormone and signaling systems mentioned in the study.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Background Gibberellins are key regulators of plant growth and development, but their involvement in hormonal crosstalk, stress-associated responses, and secondary metabolism remains poorly understood, particularly in woody plants. In Eucalyptus occidentalis, a species valued for its environmental adaptability and diverse secondary metabolites, the transcriptional responses to altered gibberellin status remain largely unexplored. In this study, RNA sequencing was used to investigate the responses of E. occidentalis seedlings to exogenous gibberellic acid (GA) and paclobutrazol (PAC), an inhibitor of gibberellin biosynthesis, with a focus on hormonal signaling, stress-associated responses, and secondary metabolic pathways. Results Both treatments induced extensive transcriptional reprogramming, with GA eliciting a broader response than PAC. Gene Ontology enrichment analysis revealed shared downregulation of photosynthesis-associated genes and transcriptional changes in redox metabolism, protein phosphorylation, and hormone-related processes. KEGG pathway analysis further highlighted plant hormone signal transduction, MAPK signaling, and secondary metabolite biosynthesis as prominent pathways associated with treatment responses. Within hormone signaling, GA predominantly upregulated genes associated with brassinosteroid signaling, including nine of ten BAK1-annotated genes and all six TCH4-annotated genes, whereas PAC downregulated four of five AUX/IAA-annotated genes. Analysis of overlapping hormone and MAPK signaling pathways revealed differential expression of BAK1, MYC2, PP2C, and PYL genes, alongside transcriptional changes in defense-associated genes, including PR1, CHIB, and WRKY33. Analysis of secondary metabolism-related genes revealed contrasting responses in phenylpropanoid biosynthesis, with several peroxidase-encoding genes showing higher expression under GA, whereas COMT-associated genes exhibited higher expression under PAC. Furthermore, differential expression of GA20ox, GA3ox, and GA2ox genes suggested potential feedback regulation of gibberellin metabolism, while changes in NCED- and CYP707A-associated genes indicated treatment-dependent transcriptional regulation of abscisic acid metabolism. Conclusions These findings reveal both shared and distinct transcriptional responses to GA and PAC treatments, extending beyond gibberellin-associated growth regulation to photosynthetic processes, hormonal signaling, stress-associated responses, and secondary metabolism. The differential expression of hormone- and secondary metabolism-related genes highlights the broader transcriptional changes associated with altered gibberellin regulation. This study provides a transcriptomic foundation for understanding hormonal interactions in Eucalyptus occidentalis and identifies candidate genes and pathways for further investigation of the relationship between hormonal regulation and secondary metabolite biosynthesis.

</details>

### [Exometabolomics-transcriptomics reveals plant transporter-exudate associations](https://www.biorxiv.org/content/10.64898/2026.12.16.774508v1)
*Niu, F.; Theodorou, C.; Yang, S. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.16.774508 v1 · relevance 0.04

- **In one sentence**: The paper combines exometabolomics (profiling compounds released by roots or leaves) with transcriptomics (gene expression) in Arabidopsis to predict which transporter genes likely export stress-induced metabolites, using structural equation modelling and co-expression analysis, with a case study on UMAMIT29 and long-chain glucosinolate exudation under nutrient deprivation.
- **In plain words**: Plants release chemicals from their roots and leaves, but it is unclear how the plant's internal chemistry under stress connects to what it lets out. The researchers grew Arabidopsis seedlings in liquid, exposed them to immune-triggering signals or to a lack of nutrients, and measured the chemicals both inside the plant and in the surrounding liquid. They then linked those chemical changes to gene activity in transporter genes to suggest which ones may move each compound out.
- **Why it matters**: Understanding which transporters move compounds out of plants could help explain how plants communicate with soil microbes and defend themselves. The text reports that predicted transporter-metabolite pairs matched earlier experimental evidence and that one prediction was checked in a case study, but the text does not show how broadly the approach will generalize beyond these conditions and this plant.
- **Background needed**: - Exudates: compounds a plant releases from its roots (rhizosphere) or leaf surface (phyllosphere) into its environment.
- Metabolites: small chemical molecules made by an organism, such as sugars, amino acids and defence compounds.
- Exometabolomics: measuring the metabolites released outside the plant, compared with metabolomics, which measures those inside tissue.
- Transcriptomics: measuring which genes are switched on and how strongly, here used as a proxy for transporter activity.
- Transporters: membrane proteins that move molecules across cell boundaries, including out of cells.
- Immune elicitors: molecules that trigger a plant's defence response, used here to mimic stress.
- Structural equation modelling and co-expression analysis: statistical methods that find relationships between measured variables, such as gene activity and chemical levels. They suggest links but do not prove cause.
- Glucosinolates: sulfur-containing defence compounds typical of the mustard family, which includes Arabidopsis.
- UMAMIT29: a specific transporter protein, previously associated with moving compounds out of cells. · level: research-level

<details><summary>Original abstract</summary>

Plants actively reshape the chemistry of the rhizosphere and phyllosphere through the release of specialized and primary metabolites, yet how stress-induced intracellular metabolic reprogramming is coupled to selective exudation remains poorly understood. Here we establish an integrated exometabolomics-transcriptomics framework to identify candidate exporters underlying stress-responsive exudation in Arabidopsis thaliana. Using hydroponically grown seedlings exposed to immune elicitors and nutrient deprivation, we profiled metabolites in paired seedling tissues and exudates and found that each perturbation generated a distinct chemical signature, with exudates exhibiting stronger treatment specificity than internal metabolite pools. To connect exudate responses to transporter function, we integrated metabolite variation with transporter gene expression using structural equation modelling and co-expression analysis, assigning candidate exporters to metabolites across four treatments. Transcript modules associated with exudate metabolites were enriched for transporter genes, whereas those associated with seedling metabolites mainly reflected broader metabolic reprogramming. Predicted transporter-metabolite pairs recapitulated previous experimental evidence, and were validated in a case study on the exudation of long-chain glucosinolates by UMAMIT29 in response to nutrient deprivation. Together, this work provides a general strategy for linking exudate chemistry to candidate exporters and a resource for dissecting the molecular basis of plant chemical communication.

</details>

## Bioengineering and synthetic biology

### [A framework for exploiting evolutionary regulatory sequence diversity for large-scale synthetic biology.](https://www.biorxiv.org/content/10.64898/2026.12.18.775146v1)
*Alvarez-Gonzalez, G.; Williamson, J. J.; Fulton, S. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.18.775146 v1 · relevance 0.15

- **In one sentence**: A computational framework that screens regulatory DNA sequences (promoters and 3'UTRs) from evolutionarily diverse species against five design criteria, used to build and characterise a diverse parts library for Saccharomyces cerevisiae (baker's yeast).
- **In plain words**: Engineered genetic circuits often use a small set of on/off switches and control elements that were tested one at a time, and they can behave unpredictably when many are combined. This paper describes a method for finding a wide, varied set of these DNA control elements in related species of yeast-like organisms, filtered so they do not clash with the host or with each other. The authors built a library of 225 promoters and 226 3'UTRs for yeast, tested them, and reported that the resulting gene expression levels spanned about three orders of magnitude.
- **Why it matters**: Genetic designs that are larger and more complex tend to become unstable, so a more varied parts library may help make multi-gene pathways more reliable. The text reports improved genetic stability in multi-gene pathways built from the more diverse toolkit, but the scope of that test is not described in the summary, so the broader applicability is not yet established.
- **Background needed**: - Promoters are DNA regions that switch on gene expression; 3'UTRs are regions after a gene that affect how much its message is produced and how long it lasts.
- Synthetic biology assembles these parts into designed genetic circuits or pathways, often in yeast as a host organism.
- Orthologues are the matching versions of a gene in different species.
- Homology means sequence similarity; repetitive or highly similar sequences can cause constructs to recombine or break during assembly or propagation.
- Genetic stability means a construct keeps working as designed over many cell generations rather than mutating or being lost.
- Unsupervised clustering groups similar items without labelled examples, used here to pick a varied subset. · level: intermediate

<details><summary>Original abstract</summary>

In synthetic biology, DNA toolkits commonly rely on regulatory parts characterised in isolation. As designs increase in complexity and size, emergent properties between these parts and their context can arise that compromise the assembly, integrity and long-term stability of constructs. To address this, we developed a hierarchical framework for identifying regulatory sequences across evolutionarily divergent species, that selects candidates against five criteria simultaneously: functional diversity, unintended context-dependent activity, homology to the host genome, sequence repetition and homology within the library, and compatibility with existing DNA assembly methods. Using this framework we generated a highly sequence-diverse collection of promoters and 3'UTRs for Saccharomyces cerevisiae. From this collection, unsupervised clustering-based sampling selected a diversified subset of 225 promoters and 226 3'UTRs for characterisation. Gene expression from these parts spanned three orders of magnitude and both mirrored and extended beyond the distributions of their endogenous orthologues. We additionally provide over 6,000 sequences meeting the same design criteria. We further demonstrate the use of the diverse characterised parts in combinatorial multi-gene pathways, showing improved genetic stability over constructs derived from less diverse toolkits. The framework developed here provides a generalisable approach for generating regulatory sequence libraries for stable, large-scale synthetic genetic designs.

</details>

### [De novo design of high-affinity miniproteins that inhibit α-synuclein fibril formation](https://www.biorxiv.org/content/10.64898/2026.12.14.773951v1)
*Bachas, S.; Tran, V. Q.; Werner, S. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.14.773951 v1 · relevance 0.05

- **In one sentence**: Computationally designed miniproteins that bind alpha-synuclein, a disordered protein tied to Parkinson's disease, and inhibit its aggregation into fibrils, using beta-strand augmentation on a biologically informed template.
- **In plain words**: Parkinson's disease is linked to a protein called alpha-synuclein clumping into fibrils, a process that is hard to target because the protein has no fixed shape. The researchers used computer-based protein design to build small binding proteins modeled on a region of alpha-synuclein, then screened and refined them. The best candidates bound the protein in the nanomolar range, stayed stable at high temperatures, and slowed both spontaneous clumping and growth from seeds.
- **Why it matters**: Targeting disordered proteins like alpha-synuclein is a long-standing difficulty, so a designed binder that blocks fibril growth is a useful proof of concept. The work is still at the laboratory stage, with no animal or cell-based disease testing described in the text, so its relevance to treatment is uncertain.
- **Background needed**: - Alpha-synuclein: a brain protein that normally helps regulate synaptic vesicles; in disease it misfolds and aggregates into amyloid fibrils.
- Intrinsically disordered protein: a protein without a stable 3D shape, which makes it hard to target with drugs.
- De novo protein design: building new proteins from scratch with computer tools rather than modifying natural ones.
- Miniprotein: a small, single-domain engineered protein.
- Beta-strand / beta-hairpin: common flat, sheet-like structural elements in proteins.
- KD (dissociation constant): a measure of binding strength; lower means tighter binding. Nanomolar means billionths of a mole per litre.
- Biolayer interferometry, FIDA, NMR, CD: lab methods for measuring binding, structure and stability.
- Fc fusion: attaching a protein to an antibody tail region to extend its use or detection.
- Seeded growth: adding existing fibril fragments to speed up aggregation, used to test inhibitors. · level: research-level

<details><summary>Original abstract</summary>

De novo protein design enables programmable molecular recognition, yet intrinsically disordered proteins (IDPs) remain challenging targets because they lack well-defined structural interfaces. -synuclein (Syn), a protein involved in synaptic vesicle regulation, undergoes pathological aggregation into amyloid fibrils associated with Parkinson's disease and related synucleinopathies. Selective stabilization of local conformational states offers a potential strategy for modulating amyloid assembly. Here, we use {beta}-strand augmentation as a design principle and the Syn segment encompassing the AS69-bound {beta}-hairpin core as a biologically informed template to generate miniproteins that inhibit fibril formation. Combining generative protein design with rapid cell-free expression and biolayer interferometry (BLI), we identified BB-6, a single-domain miniprotein with a dissociation constant (KD) of 60.1 nM for full-length Syn, from an initial panel of 24 designs. Flow-induced dispersion analysis (FIDA) independently supported recognition of full-length monomeric Syn in solution, yielding an apparent KD of 31 nM. Subsequent phage-display screening of 1,000 computationally designed miniproteins expanded the sequence and predicted scaffold diversity of the binder panel. Selected fragment crystallizable (Fc) fusions exhibited apparent single-digit nanomolar binding affinities. BB-6 and HS-31 retained nanomolar binding to the familial Parkinson's disease-associated A53T and E46K variants. Chemical protein footprinting and residue-resolved nuclear magnetic resonance (NMR) measurements supported recognition of the intended Syn region, while circular dichroism (CD) revealed binding-associated gains in ordered secondary structure. BB-6 exhibited low nonspecific binding in a baculovirus-particle enzyme-linked immunosorbent assay (BVP ELISA) in both His-tagged and Fc-fused formats. HS-31 displayed an apparent melting temperature of 76 {degrees}C, and BB-6 remained incompletely unfolded at 90 {degrees}C. Both miniproteins inhibited spontaneous aggregation at substoichiometric concentrations, reduced elongation-dominated seeded growth by more than 90% at equimolar concentrations relative to Syn monomer. Together, these findings demonstrate that biologically informed conformational templates, generative protein design and experimental optimization enable the engineering of high-affinity, thermally robust miniproteins that modulate the assembly of IDPs, providing a framework for targeting pathological protein aggregation.

</details>

## Mathematical biology (arXiv)

Nothing notable this time.

## Epidemiology

### [Impact of Botswana's 2-dose HPV vaccination program on HPV prevalence among women with HIV, 2023-2024](https://www.medrxiv.org/content/10.64898/2026.12.16.26370145v1)
*Mathoma, A.; Nthoiwa, N.; Lewis, R. M. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.16.26370145 v1 · relevance 0.05

- **In one sentence**: Repeat cross-sectional comparison (2019-2020 vs 2023-2024) of HPV type prevalence among sexually experienced young women living with HIV aged 18-22 in Botswana, after a 2-dose quadrivalent HPV vaccine program for girls was introduced in 2015.
- **In plain words**: Botswana started giving girls aged 9 to 13 a two-dose HPV vaccine in 2015. This study compared how often the vaccine-targeted HPV types showed up in young women with HIV before and after the program, using vaginal swabs. The vaccine-type infections were about 80% less common in 2023-2024 than in 2019-2020 (7.4% vs 37.4%), while other HPV types stayed about the same.
- **Why it matters**: Early evidence that a school-based vaccine program is cutting the HPV types it targets in a group at higher risk of HPV infection and cervical cancer, which is relevant to planning vaccine programs in similar settings. The text does not report cervical cancer outcomes, so any link to fewer cancers is a projection the authors suggest, not something measured here.
- **Background needed**: - HPV (human papillomavirus) is a common sexually transmitted virus; some types cause most cervical cancers.
- The quadrivalent vaccine (4vHPV) targets four types: HPV 6, 11, 16 and 18.
- Prevalence means the share of people in a group who test positive at a given time.
- Prevalence ratio (aPR) compares prevalence between two periods; here it is adjusted for age, demographics and sexual behavior. A value of 0.20 means about one-fifth the prevalence.
- Women with HIV (WLHIV) are split into those who acquired HIV after birth (non-perinatal) and those who had it from birth (perinatally acquired, WLHIV-PA).
- Cross-sectional studies sample different people at each time point rather than following the same individuals.
- Sample sizes are modest (175 women in 2023-2024, 265 in 2019-2020), and the text gives confidence intervals that are wide for the perinatal group. · level: intermediate

<details><summary>Original abstract</summary>

In 2015, Botswana introduced 2-dose quadrivalent (4vHPV) human papillomavirus (HPV) vaccination for girls aged 9-13 years. We assessed HPV vaccine impact among sexually experienced women living with HIV (WLHIV) aged 18-22 years using repeat cross-sectional studies conducted in 2019-2020 and 2023-2024 (first vaccinated cohort). Participants self-reported demographic, vaccination, and behavioral characteristics. Vaccination was verified using school and health facility records for 2023-2024 participants. Self-collected vaginal swabs were tested for 28 HPV types. Prevalences of 4vHPV types (HPV6/11/16/18) and 24 non-4vHPV types in 2023-2024 (N=175) were compared to prevalences in 2019-2020 (N=265) using prevalence ratios adjusted for demographic and sexual behavior characteristics (aPR) among sexually experienced WLHIV with valid HPV typing results. In 2023-2024, 122 WLHIV had non-perinatally acquired HIV (WLHIV-nPA) and 53 had perinatally-acquired HIV (WLHIV-PA). The 2019-2020 study included 200 WLHIV-nPA and 65 WLHIV-PA. Most WLHIV (89.1%) in 2023-2024 had received >=1 HPV vaccine dose. 4vHPV-type prevalence was 80% lower in 2023-2024 than 2019-2020 (7.4% vs 37.4%; aPR [95% CI]: 0.20 [0.12, 0.36]) among WLHIV overall, 70% lower among WLHIV-nPA (9.8% vs 36.0%; aPR: 0.30 [0.16, 0.53]), and 96% lower among WLHIV-PA (1.9% vs. 41.5%; aPR: 0.04 [0.01, 0.32]). Non-4vHPV-type prevalence (range: 81.1%-86.9%) was comparable between 2023-2024 and 2019-2020 in each group (aPR range: 1.00-1.02). Our study demonstrates impact of Botswana's high-coverage, school-based 2-dose 4vHPV vaccination program on vaccine-type prevalence among young WLHIV, which could lead to reductions in cervical cancer in Botswana.

</details>

### [Screening Utility and Short-Form Validation of the CEBRACS among Non-Clinical College Students: An Integrated CFA, Rasch, and ROC Analysis](https://www.medrxiv.org/content/10.64898/2026.12.14.26370466v1)
*Castaneda, G.; Lee, M. J.; Kang, J. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.14.26370466 v1 · relevance 0.05

- **In one sentence**: A multi-stage psychometric evaluation of the CEBRACS questionnaire among 750 non-clinical college freshmen, testing its three-factor hierarchical structure, item calibration, gender invariance, classification accuracy, and a proposed 8-item short form for detecting early weight-conscious drinking risk.
- **In plain words**: Researchers looked at a questionnaire that measures eating behaviors some students use to offset calories from alcohol, and asked whether it can reliably flag students at early risk of drinking with weight concerns in mind. They tested it on 750 first-year students at eight U.S. universities and also built a shorter 8-item version. The reported results suggest the full questionnaire and the short form classify students about equally well, though the accuracy numbers are modest (AUCs of 0.57 to 0.68).</plain>
<parameter name="why">Short, validated screening tools could help universities identify students who may need support before problems develop, but the text is a single study with internal cross-validation only. Its practical value depends on replication in other samples; the text does not show outcomes such as later drinking or health harm.
- **Background needed**: - Weight-conscious drinking (WCD): drinking alcohol while trying to control weight, for example by cutting food or compensating for calories.
- CEBRACS: a self-report questionnaire measuring compensatory eating behaviors linked to alcohol use.
- Confirmatory factor analysis (CFA): a statistical check of whether questionnaire items group into the subscales the designers intended; a second-order version tests a higher-level umbrella factor.
- Rasch / rating scale model: a method for estimating how hard each item is to endorse, measured in "logits" (a log-odds scale centered near zero).
- Gender invariance (Mantel-Haenszel tests): checks whether items work the same way for men and women.
- ROC curve and AUC: measures how well a score separates people with and without a condition; 0.5 is chance and 1.0 is perfect.
- DeLong test: a method for comparing two AUCs.
- Cronbach-style consistency and "floor compression": floor compression means scores bunching at the low end, which can hide true cases. · level: research-level

<details><summary>Original abstract</summary>

This study conducted a multi-stage psychometric evaluation among non-clinical college freshmen across eight U.S. universities (N = 750) to assess the screening utility and short-form validation of the Compensatory Eating Behaviors in Response to Alcohol Consumption Scale (CEBRACS) for detecting early-stage weight-conscious drinking (WCD) risk. Expanding on the three-factor structure of Enea et al. (2026), a second-order confirmatory factor analysis (SO-CFA) confirmed a robust hierarchical multidimensional structure (CFI = .99; TLI = .99; RMSEA = .04). Item calibration via the rating scale model (RSM) yielded item difficulty estimates ranging from -1.27 to 1.80 logits, and RSM-adjusted Mantel-Haenszel tests confirmed gender invariance across all subscales. ROC analyses and DeLong tests revealed that CFA-weighted RSM scores yielded equivalent classification accuracy compared to raw sum scores across all subscales and the composite (ps > .05; AUCs = .57-.68). Internal cross-validation supported the development and initial validation of the CEBRACS-8 short-form, which achieved identical discriminatory capacity (AUC = .68), excellent consistency (t = .95), and high classification concordance ( = .84) with the composite. To optimize campus screening, this study developed the Temporal-Progressive Administrative Sequencing (TPAS) and Hierarchical Dual-Cutoff Screening-Triage Protocol (HDSTP) frameworks. Concomitantly, the adaptive item-sequencing of TPAS and sequential triage gating of HDSTP function synergistically to preserve screening sensitivity while mitigating the inflation of false-negative rates driven by floor compression. Together, the validated composite and CEBRACS-8 screening instruments provide a scalable blueprint for automated campus triage, capable of capturing early-stage WCD risk and guiding risk-tailored interventions for the non-clinical college population.

</details>

## Infectious diseases

### [Communicating genomic data to microbiological and public health specialists: a customisable clinical genome report and its application to Klebsiella pneumoniae](https://www.medrxiv.org/content/10.64898/2026.12.18.26369356v1)
*Rodrigues, C. M.; Jolley, K. A.; Crestani, C. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.18.26369356 v1 · relevance 0.05

- **In one sentence**: This paper describes customisable clinical and technical genome reports, generated automatically from bacterial whole genome sequence data, tailored for clinicians, infection control and public health staff, and applied to Klebsiella pneumoniae within the KlebNET surveillance platform.
- **In plain words**: Labs can now read the full genetic code of bacteria, but that code is hard for doctors and public health workers to use. This paper describes a way to turn genetic results into short, automatic reports written for different readers: one page for clinicians, a section for infection control and public health staff, and a detailed version for genomics experts. The authors built these for Klebsiella bacteria, which can cause hard-to-treat infections, and made the underlying code freely available.
- **Why it matters**: Genome sequencing only helps patient care and disease tracking if the results reach non-specialists in a usable form. The paper offers one concrete, open-source approach to that translation step, which may matter for hospitals and surveillance networks more broadly. The text reports user survey and focus group input, but does not measure whether the reports change clinical decisions or outcomes, so its practical impact is still unshown.
- **Background needed**: - Whole genome sequencing (WGS): reading the complete DNA of a bacterium to identify its type, resistance genes and relatedness to other samples.
- Klebsiella pneumoniae: a bacterium that causes pneumonia, bloodstream and urinary infections, often in hospitals, and can resist many antibiotics.
- Genomic surveillance: tracking pathogens across hospitals and countries using their genetic data.
- BIGSdb: a database platform for storing and analysing bacterial genome data.
- Bioinformatic tools: software programs (here Kleborate, Kaptive, PlasmidFinder) that extract specific information such as resistance genes, capsule types and plasmids from raw genome data.
- Focus group testing: showing draft materials to target users and collecting their feedback. · level: intermediate

<details><summary>Original abstract</summary>

Background: The increasing availability of bacterial whole genome sequence (WGS) data necessitates methods to report clinically relevant information extracted from genomes for professionals not trained in handling or interpreting genomic data. We aimed to develop multi-level customized genome reports appropriate for target users with different clinical, microbiological or public health requirements. We devised a data structure/generic format for genome report generation; and implemented clinical and technical reports for Klebsiella species genomic data. Methods: As part of the KlebNET Genomic Surveillance Platform (GSP), we used an informal survey to database users to inform the development of genomic reports as part of service development (52 respondents from 31 countries). Based on the survey results, two single-genome reports, one clinical and one technical, were devised with tailored language and format, further refined through focus group testing (six sessions with clinicians, infection prevention and control teams, public health specialists from five countries, total 50 attendees). These reports were implemented for Klebsiella species using BIGSdb, code was generated to run bioinformatic tools (Kleborate, Kaptive and PlasmidFinder) and pull results into a report template to output as a PDF or html. Results: The clinical report is designed for clinical purposes or action, with Section 1 focussed on traditional microbiological characteristics (appropriate for clinicians), and Section 2 for epidemiological purposes (for infection control and public health practitioners). The technical report provides detail on genomic data and quality metrics (for genomics specialists). The reporting code/format are available as open-source code suitable for adaptation and integration in other bioinformatics platforms/pipelines and for any bacterial species. These report formats have been integrated into the BIGSdb platform for the Klebsiella pneumoniae Species Complex. Conclusion: We demonstrate how the complexity of genomic data can be made available in an automated and tailored manner to improve the clinical and public health impact of WGS for bacterial pathogens.

</details>

## Public and global health

### [Progress Towards Sustainable Development Goal 3 in Ghana: Analysis of Maternal, Neonatal and Child Health Indicators, 2019-2023](https://www.medrxiv.org/content/10.64898/2026.12.14.26370493v1)
*Piersson, A. D.; Amlalo, J.; Quartei, S. T. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.14.26370493 v1 · relevance 0.06

- **In one sentence**: A descriptive analysis of Ghana's 2019–2023 routine health-ministry data on maternal, newborn, under-5, malaria, midwife-density and stunting indicators, benchmarked against WHO targets and SDG 3 thresholds, with a focus on regional inequality.
- **In plain words**: This paper looks at whether Ghana is making progress on the United Nations goal of better health for mothers, newborns and young children. The authors used the government's own yearly health reports from 2019 to 2023 and compared national and regional figures against international targets. They found that national averages often hid large differences between regions, and that some regions moved in the opposite direction from the country as a whole.
- **Why it matters**: It shows how a single national average can look like steady progress while some regions lag or get worse, which matters for any goal that promises to "leave no one behind." The paper is descriptive and relies on routine government reports, so its conclusions about cause are limited; it mainly points to where monitoring should be improved.
- **Background needed**: - SDG 3 is the UN Sustainable Development Goal for good health and well-being, with targets to 2030.
- Maternal mortality: deaths of women during pregnancy or childbirth, counted per 100,000 live births.
- Neonatal and under-5 mortality: deaths of newborns (first 28 days) and children under five, per 1,000 live births.
- Skilled birth attendance: share of births assisted by trained health workers; WHO's aspirational target is 90%.
- Case-fatality: the share of people with a disease who die from it.
- Stunting: being too short for one's age due to chronic undernutrition.
- Regional disaggregation: splitting national figures by region to see differences; Ghana created six new regions during this period, which complicates comparisons over time.
- Routine reporting: data collected through ordinary administrative health systems rather than dedicated surveys. · level: intermediate

<details><summary>Original abstract</summary>

The reduction of maternal, adolescent, and child mortality remains one of the most closely watched markers of health system performance worldwide, and it sits at the centre of Sustainable Development Goal (SDG) 3. This study compared institutional maternal, neonatal, and under-5 mortality; skilled birth attendance; malaria case-fatality; midwifery density; and childhood stunting, sourced from Ghana's Ministry of Health Holistic Assessment Reports, against WHO benchmarks and SDG 3.1/3.2 thresholds. Skilled birth attendance rose from 61.7% to a 2021 peak of 66.5% before declining to 64.2% by 2023, with no region approaching WHO's 90% target. Institutional maternal mortality showed no consistent decline (96.8[-&gt;]89.2 per 100,000 live births), remaining far above the SDG 3.1 threshold of < 70, though twelve of sixteen regions improved. Neonatal mortality declined fairly consistently (6.62[-&gt;]4.94 per 1,000 live births) with narrowing regional dispersion by 2023, whereas under-5 mortality showed no net national improvement and persistently high regional inequality. Malaria case-fatality roughly halved nationally, yet regional dispersion more than doubled, with one region deteriorating sharply against the broader trend. Midwife density appeared to more than double from 2019 to 2021, though this coincided with the first disaggregated reporting of six newly created regions, complicating causal interpretation. Stunting declined most consistently of all indicators (>50% reduction) without narrowing regional inequality. Across nearly every indicator, national aggregates masked substantial and often divergent regional trajectories, with Greater Accra and Ashanti recurrently underperforming despite concentrated health infrastructure, while several newly created regions showed data limitations affecting interpretation. These findings suggest Ghana's aggregate progress toward SDG 3 obscures persistent, indicator-specific regional inequities that routine national reporting, as currently structured, is not structured to capture. This underscores the need for disaggregated, equity-focused monitoring frameworks to achieve the SDG's "leave no one behind" principle by 2030.

</details>

### [Undiagnosed Chronic Obstructive Pulmonary Disease and Multimorbidity in Low and Middle-Income Countries](https://www.medrxiv.org/content/10.64898/2026.12.15.26370500v1)
*Flores, O. F.; Siddharthan, T.; Mendes, R. G. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.15.26370500 v1 · relevance 0.05

- **In one sentence**: A cross-sectional analysis of 10,709 adults aged 40+ in Nepal, Peru and Uganda finds that spirometry-confirmed COPD, mostly undiagnosed, raises estimated multimorbidity prevalence and is linked to lower EQ-5D health-status scores.
- **In plain words**: Chronic obstructive pulmonary disease (COPD) is a lung disease that often goes unrecognised in poorer countries. This study used breathing tests in adults over 40 in Nepal, Peru and Uganda to find people with COPD, and compared them with what people reported about their own health. Most people with COPD on the breathing test had never been told they had it, and counting them raised the share of people with several long-term conditions.
- **Why it matters**: Health surveys that rely on what people say about their diagnoses may miss a common lung disease, which can distort how common multiple long-term conditions appear and how much they affect quality of life. The findings suggest better lung testing could matter for planning care in low- and middle-income countries, though the text does not show what interventions would follow.
- **Background needed**: - COPD: a long-term lung disease causing breathlessness, usually linked to smoking or smoke exposure, including indoor cooking smoke.
- Spirometry: a breathing test that measures how much air a person can blow out and how fast; a post-bronchodilator version is taken after an inhaled medicine that opens airways, and is used to confirm COPD.
- Multimorbidity: having two or more long-term conditions at once, such as diabetes, arthritis, or high blood pressure.
- Undiagnosed COPD: confirmed by the breathing test but never reported by the person as a diagnosis.
- EQ-5D: a standard questionnaire scoring self-rated health and quality of life.
- Cross-sectional: data collected at a single point in time, so it shows association, not cause.
- Global south: a loose term for lower- and middle-income regions. · level: intermediate

<details><summary>Original abstract</summary>

IntroductionChronic obstructive pulmonary disease (COPD) often remains undiagnosed in the global south. Studies relying on self-reported COPD therefore likely underestimate the prevalence of multimorbidity and obscure the impact of COPD. We set out to estimate the prevalence and cooccurrence of other long-term conditions with COPD, quantify how incorporating spirometry-defined COPD alters multimorbidity prevalence, and examine associations between undiagnosed COPD and health-status. MethodsWe conducted a cross-sectional analysis of 10,709 adults aged [&ge;]40 years from Nepal, Peru and Uganda. Long-term conditions were self-reported, with multimorbidity defined as [&ge;]2 conditions. COPD was defined using quality-assured post-bronchodilator spirometry. Undiagnosed COPD was defined as spirometry-confirmed COPD without self-report. We report prevalence estimates and associations with health status examined using regression models. ResultsThe prevalence of multimorbidity based on self-reported long-term conditions was 6.9%(95%CI6.4-7.3). Among participants with spirometry-defined COPD(n=995), 95% had no prior diagnosis and were classified as having undiagnosed COPD. Replacing self-reported COPD with spirometry-defined COPD increased the prevalence of multimorbidity to 8.4%(95%CI7.8-8.9). Participants with undiagnosed COPD compared to those without COPD had lower EQ-5D scores overall, including among those with co-occurring arthritis, diabetes, and hypertension (p<0.05). Incorporating spirometry-defined COPD increased the prevalence of respiratory comorbidity across cardiometabolic conditions. ConclusionsUndiagnosed COPD alters multimorbidity estimates and is embedded within cardiometabolic disease in global south populations. Reliance on self-reported COPD underestimates both the prevalence of multimorbidity and the impact of COPD on quality of life. Improved detection of COPD is important for accurately characterising and managing multimorbidity in resource-constrained settings.

</details>

## Psychiatry and neurology

### [Digital Mobility Measures Detect Progression in Prodromal Parkinson's: Implications for Clinical Trials](https://www.medrxiv.org/content/10.64898/2026.12.17.26370047v1)
*Ziv, A.; Levanon, N.; Vacknin-Greenblat, R. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.17.26370047 v1 · relevance 0.10

- **In one sentence**: A wearable lower-back accelerometry composite (the Digital Proximity Index) is reported to track motor progression in prodromal Parkinson's disease more sensitively than MDS-UPDRS-III, with a sample-size estimate favouring the digital endpoint for trials.
- **In plain words**: Parkinson's disease can start years before doctors can diagnose it, and trials of new treatments need a way to detect early change. This study wore small sensors on people's lower backs for days at a time, combined many movement features into one score, and compared that score with standard clinical exams in people with no symptoms but biological signs of the disease, healthy controls, and early patients. The authors report that the score rose across disease stages and over one year in the prodromal group, while the standard exam did not change until diagnosis.</plain>
<parameter name="why">If wearable measures can detect early change with fewer participants, they could make trials of disease-slowing drugs smaller and faster. The text supports this only for the reported cohort and sample-size model; whether it holds in other populations or as a regulatory endpoint is not shown here.
- **Background needed**: - Prodromal stage: the early period before clinical diagnosis, here defined by biological markers (NSD-ISS staging).
- Accelerometer: a motion sensor; here worn on the lower back for 24/7 recording.
- Logistic regression with L2 regularization: a statistical method that classifies groups from many features while limiting overfitting.
- Digital Proximity Index (DPI): the composite score built from 117 movement features, trained to separate early PD from healthy controls.
- MDS-UPDRS-III: the standard clinician-rated motor exam used in Parkinson's trials.
- DaT binding: a brain scan measure of dopamine-producing nerve terminals; lower binding indicates more neuronal loss. The reported correlation with DPI is modest (r = -0.23).
- Sample size and statistical power: the number of participants needed to detect a given effect with a set probability (here 80%). · level: research-level

<details><summary>Original abstract</summary>

Background Digital mobility measures have been used to identify subtle motor changes in early Parkinson's disease (PD) however there is lack of evidence on their ability to identify progression in the prodromal stage. Objectives To test whether a wearable-derived Digital Proximity Index (DPI) tracks motor progression and is more sensitive than the gold-standard clinical outcomes. Methods Lower-back 24/7 accelerometry was collected from 532 biologically defined (NSD-ISS-staged) prodromal, healthy controls (HC) and clinically diagnosed persons with PD. An L2-regularized logistic regression discriminated early PD (<=2 years) from HC using 117 features, yielding the digital index score. DPI was compared between NSD-ISS stages and over time. Association to neuronal deficits and implications for sample size were examined. Results Median DPI rose monotonically across NSD-ISS stages (p<0.001) distinguishing HC from prodromal stage (p<=0.042), whereas MDS-UPDRS-III remained unchanged until clinical diagnosis. DPI correlated inversely with DaT binding (r=-0.23, p=0.005). Among 72 prodromal participants with a one-year follow-up, DPI increased by +6.1 points in prodromal participants versus no comparable drift in HC (-0.9 points/year). As a single endpoint, the digital index required approximately one-third of the per-arm sample needed by MDS-UPDRS-III to detect 30% slowing of progression at 80% power. Conclusions Passively recorded mobility measures, summarized as a single composite score, are more sensitive than standard clinical assessment in the prodromal stage of PD and capture disease progression. Sample size analyses showed that this digital endpoint requires fewer participants to assess motor progression than traditional clinical outcomes supporting the potential integration in disease-modifying trials.

</details>

### [Comparing dimensions of interoception in epilepsy and functional non-epileptic seizures](https://www.medrxiv.org/content/10.64898/2026.12.17.26370747v1)
*Elkommos, S.; Koreki,, A.; Spencer, R. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.17.26370747 v1 · relevance 0.09

- **In one sentence**: Compares three dimensions of interoception (heartbeat tracking and discrimination accuracy, self-rated body perception, and metacognitive confidence-accuracy match) across people with epileptic seizures, functional (dissociative) seizures and healthy controls.
- **In plain words**: Doctors sometimes struggle to tell apart two kinds of seizures: those caused by abnormal electrical activity in the brain (epilepsy) and those that are functional, meaning the brain's control of movement and awareness is disrupted without a typical electrical seizure. This study asked how well people in each group sense their own internal body signals, such as heartbeat, and how well they judge whether their own sensing is accurate. Both seizure groups reported higher body awareness and were less accurate at tracking their heartbeat than healthy controls, but the functional seizure group was less confident in a useful way on one heartbeat task.
- **Why it matters**: The work points to a possible difference in how people evaluate their own bodily signals, which may matter for how seizures are perceived and reported and for why some people develop functional seizures alongside epilepsy. The text does not show that this difference explains or predicts either condition, so the link remains a hypothesis for further study.
- **Background needed**: - Interoception: the sense of signals from inside the body, such as heartbeat, breathing and gut feelings.
- Heartbeat tracking task: the person counts or times their own heartbeats without touching their pulse; accuracy is compared with a measured heart rate.
- Heartbeat discrimination task: the person judges which of two tone sequences matches their heartbeat.
- Metacognitive awareness: how well a person's confidence in a judgement matches whether that judgement was actually correct.
- Functional (dissociative) seizures: seizure-like episodes with no abnormal electrical brain pattern; they are a neurological and psychiatric condition, not faked.
- Correction for multiple comparisons: an adjustment that reduces false positives when many statistical tests are run.
- Sample sizes: 37 functional seizure, 48 epilepsy and 34 healthy control participants. · level: research-level

<details><summary>Original abstract</summary>

Abstract Objectives: Interoception encompasses the perception, integration and interpretation of internal bodily signals. Alterations in interoception have been demonstrated in people with functional/dissociative seizures (FS), but relatively little is known about interoception in epilepsy. We compared multiple dimensions of interoception in people with epileptic seizures (ES), FS and healthy controls (HC). We hypothesised that people with ES would exhibit alterations in interoception compared with HC, and that metacognitive interoceptive awareness would differ between ES and FS groups. Methods: Thirty-seven participants with FS, 48 with ES and 34 HC completed measures of (1) interoceptive accuracy, assessed using a heartbeat tracking task (HTT) and heartbeat discrimination task (HDT); (2) interoceptive sensibility, assessed using the Body Perception Questionnaire; and (3) metacognitive interoceptive awareness, assessed through the correspondence between trial-by-trial confidence ratings and objective interoceptive task performance. Results: Both ES and FS groups demonstrated significantly elevated interoceptive sensibility and reduced HTT accuracy compared with HC, with no significant differences between the clinical groups on these measures. Whilst HDT accuracy did not differ significantly between groups, metacognitive interoceptive awareness on the HDT was significantly lower in FS than ES (mean 0.50 vs 0.60, p = 0.005), surviving correction for multiple comparisons. The association between HDT awareness and diagnostic group persisted after accounting for anxiety and depression (p = 0.009). Conclusions: People with epilepsy and functional seizures exhibit similarities in subjective bodily experiences and cardiac interoceptive task performance, but differ in their metacognitive appraisal of interoceptive information on the HDT. These findings highlight the importance of distinguishing bodily perception from the ability to evaluate the reliability of that perception. Further investigation of these dimensions may advance our understanding of seizure perception and reporting in epilepsy, and vulnerability to the development of comorbid functional seizures.

</details>

## Oncology

### [First-in-human clinical trial of WTX-330, a tumor-activated IL-12 molecule, in patients with advanced solid tumors](https://www.medrxiv.org/content/10.64898/2026.12.17.26369409v1)
*Mahalingam, D.; Opyrchal, M.; Luke, J. J. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.17.26369409 v1 · relevance 0.03

- **In one sentence**: A first-in-human Phase 1 trial of WTX-330, a tumor-activated prodrug form of recombinant human IL-12, in 25 patients with advanced solid tumors, reporting safety, pharmacokinetics, on-treatment tumor biopsy changes and early response.
- **In plain words**: Interleukin-12 is a signaling protein that can strongly switch on the immune system against cancer, but in past trials it caused serious side effects. This study tested WTX-330, a version designed to become active mainly inside tumors, in 25 people with hard-to-treat solid tumors given by IV every two weeks. The team reports that side effects were mostly mild to moderate, that tumor samples showed signs of immune activation, and that one patient had a confirmed partial response and five had stable disease.
- **Why it matters**: It addresses the main reason IL-12 was dropped as a cancer drug, which was toxicity, so a tumor-restricted design is a plausible way to reuse it. The response data are very limited (one partial response among 18 evaluable patients), so this is an early safety and signal-finding study rather than evidence of clinical benefit.
- **Background needed**: - Cytokines are messenger proteins that coordinate immune responses; IL-12 is a strong one that activates T cells and natural killer cells.
- A prodrug is an inactive form of a drug that becomes active only after a change in the body; here the intent is activation within tumors.
- Phase 1 trials mainly test safety and dose; dose escalation means increasing doses in cohorts to find a tolerable level.
- Pharmacokinetics (PK) describes how much drug is in the blood over time; pharmacodynamics (PD) describes its biological effects.
- Cytokine release syndrome is an overactive immune reaction causing fever and related symptoms.
- Stable disease and partial response are standard tumor-response categories, with partial response meaning a clear shrinkage.
- The text reports 22-fold higher total plasma exposure but 5-fold less active cytokine than historical recombinant IL-12 at the 0.024 mg/kg dose. · level: research-level

<details><summary>Original abstract</summary>

Interleukin-12 is a potent proinflammatory cytokine whose development as an anticancer therapy was impeded by severe toxicities. Here we conducted a Phase 1 dose escalation and expansion study of WTX-330, a tumor-activated recombinant human IL-12 (rhIL-12) prodrug, in patients with relapsed/refractory, advanced or metastatic solid tumors. The primary objectives were safety/tolerability, recommended dose (Part 1) and clinical response (Part 2). Secondary objectives included pharmacokinetics (PK), pharmacodynamics (PD) and immunogenicity. Twenty-five patients received 0.016-0.032 mg/kg WTX-330 intravenously every two weeks. WTX-330 had a manageable safety profile associated primarily with Grade 1-2 treatment-related adverse events, most frequently cytokine release syndrome (64% of patients). When dosed at 0.024 mg/kg, WTX-330 had 22-fold greater plasma exposure than rhIL-12 historically, but with 5-fold less exposure of active cytokine. On-treatment tumor biopsies showed increased expression of IL-12/STAT4-regulated genes, improved CD8+ T cell infiltration and PD-L1 upregulation. Among 18 response evaluable patients, one patient had a confirmed partial response and five had a best overall response of stable disease. We conclude that WTX-330 produces IL-12-mediated immune activation in tumors but with low systemic exposure of active cytokine, resulting in evidence of antitumor efficacy with markedly improved tolerability compared to conventional rhIL-12 therapy.

</details>

### [Rapid metabolization of -FAC precludes its use as a PET surrogate biomarker of gemcitabine uptake in pancreatic cancer patients](https://www.medrxiv.org/content/10.64898/2026.12.17.26370641v1)
*Grkovski, M.; Russell, J.; Pillarsetty, N. V. K. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.17.26370641 v1 · relevance 0.03

- **In one sentence**: A small human PET imaging study (six pancreatic cancer patients) finds that the radiolabeled gemcitabine analog [18F]-FAC is broken down so quickly in the body that it cannot serve as a PET marker of drug delivery to tumors.
- **In plain words**: Doctors often want to see whether a chemotherapy drug actually reaches a tumor. This study tried using a radioactive tracer that resembles the pancreatic cancer drug gemcitabine, so a PET scanner could show where it goes. In six patients, most of the tracer was broken down within the first 5 minutes, and little built up in the tumors, so the scans did not show useful tumor signals.</plain>
<parameter name="why">It is a negative result that tells researchers this particular tracer is not a usable stand-in for tracking gemcitabine delivery, which is useful for others choosing imaging markers. The text reports only six patients, so it is a limited finding rather than a general verdict on drug-tracking PET.</plain>
<parameter name="background">- PET (positron emission tomography): a scan that tracks a radioactive tracer injected into the body to show where it accumulates.
- Gemcitabine: a standard chemotherapy drug used for pancreatic cancer.
- [18F]-FAC: a radioactive version of a molecule closely related to gemcitabine, proposed as a tracer that would mimic the drug.
- Metabolization: the body's chemical breakdown of a substance into other products.
- Radiometabolites: the radioactive breakdown products of the tracer.
- HPLC (high performance liquid chromatography): a lab method for separating and measuring chemical substances in a sample.
- Contrast-enhanced CT: an X-ray scan using dye to make tumors easier to see.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Background: [18F]-FAC (2'-deoxy-2'-[18F] fluoro-{beta}-D-arabinofuranosylcytosine) is a nucleoside analog with close structural similarity to gemcitabine, a common chemotherapeutic agent for pancreatic cancer. We investigated the feasibility of imaging drug delivery to tumors with [18F]-FAC positron emission tomography (PET). Results: Six patients with pancreatic ductal adenocarcinoma underwent dynamic PET (0-30 min) after intravenous [18F]-FAC injection, followed by a whole-body PET. Blood samples were collected and counted for all patients. Radiometabolites were analyzed with high performance liquid chromatography. Most of the [18F]-FAC was found to be metabolized within the first 5 minutes. Consequently, minimal accumulation and no significant focal abnormal uptake was noted in the investigated lesions, which were generally better visualized on the contrast-enhanced CTs. Conclusions: Rapid metabolization of 18F-FAC in vivo precludes its use as a PET imaging agent of drug delivery in pancreatic cancer. Key words: [18F]-FAC; Gemcitabine; Drug delivery; Metabolites; Pancreatic cancer;

</details>

## Health informatics and medical AI

### [Who actually has cancer?: A machine learning phenotype for accurate identification of cancer cases in the EHR](https://www.medrxiv.org/content/10.64898/2026.12.15.26370557v1)
*Lash, S.; Baggett, C. D.; Zipple, I. W. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.15.26370557 v1 · relevance 0.08

- **In one sentence**: A machine learning model (XGBoost) trained only on electronic health record (EHR) features identifies active cancer patients across 11 cancer types, using cancer-registry records as the labeled ground truth, with held-out test results of AUROC 0.92, precision 0.81, recall 0.86 and F1 0.83.
- **In plain words**: Hospitals often need to know which patients currently have cancer, but simply searching billing codes in medical records gives many false alarms, and official cancer registries are accurate but slow to update. This paper builds a computer model that uses only the information already in a hospital's electronic records, such as how often a patient visits, what treatments they receive, and how dense their record is, to flag likely cancer cases. On a held-out set of patients, the model performed well on the reported measures, though the text describes this as one study at one health system.
- **Why it matters**: Faster, registry-independent cancer identification could help recruit patients for clinical trials and track cancer cases in near real time. The authors suggest uses in cohort identification and surveillance, but the text does not show how the tool performs at other hospitals or with other record systems.
- **Background needed**: - EHR (electronic health record): the digital chart a hospital keeps for each patient.
- ICD-10 codes: standardized diagnosis codes used for billing; they are often entered for reasons other than confirmed cancer, so they are unreliable alone.
- Cancer registry: a database where trained staff record confirmed cancer diagnoses; accurate but delayed.
- Computable phenotype: a rule or model that uses record data to decide whether a patient has a given condition.
- XGBoost: a widely used machine learning method that combines many decision trees.
- AUROC: a 0 to 1 score for how well a model ranks true cases above non-cases (1 is perfect, 0.5 is chance).
- Precision / recall / F1: precision is the share of flagged patients who truly have cancer; recall is the share of true cases that were found; F1 balances the two.
- Training/validation/test split: data divided so the model is judged on patients it never saw during training. · level: intermediate

<details><summary>Original abstract</summary>

Objective: Computable phenotyping is widely used to identify patient cohorts in clinical data, but simple approaches (e.g., ICD-10 code matching) are unreliable for cancer, given its heterogeneity and a high frequency of spurious codes in patient records. Manually abstracted cancer registries offer accurate case ascertainment but suffer from reporting lag and incomplete EHR linkage, limiting their use for timely research. We developed and validated a cancer-type-agnostic machine learning phenotype that accurately identifies active cancer cases from EHR data alone, without registry data at the point of use. Materials and Methods: Using linked data from the UNC Health EHR, a UNC hospital-based cancer registry, and the North Carolina Central Cancer Registry, we built a Positive Class of registry-confirmed cancer cases (12,537 episodes; 12,195 patients) across 11 cancer types and a Negative Class of patients with cancer ICD-10 codes but no registry entry (13,890 episodes; 9,992 patients). EHR-derived features capturing utilization, treatment, and EHR density metrics trained an XGBoost classifier on a 70/15/15 patient-level split, evaluated by AUROC, precision, recall, and F1 score. Results: The model achieved an AUROC of 0.92, precision of 0.81, recall of 0.86, and F1 score of 0.83 on the held-out test set. Cancer-related healthcare utilization and EHR density index (drug and procedure residual) features contributed most to classification. Conclusion: This EHR-only phenotype accurately identifies cancer cases without registry dependence and offers a scalable tool for trial recruitment, cohort identification, and cancer surveillance.

</details>

### [Machine learning-based prediction of bacterial Infection-related hospital length of stay and inpatient mortality using routinely collected data from select tertiary hospitals in Uganda](https://www.medrxiv.org/content/10.64898/2026.12.14.26370488v1)
*Kyomukama, R. C.; Walakira, A.; Tumwine, C. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.14.26370488 v1 · relevance 0.07

- **In one sentence**: Retrospective machine-learning study predicting hospital length of stay and inpatient mortality for bacterial infection patients across nine Ugandan tertiary hospitals, with cross-study and internal validation and SHAP-based feature attribution.
- **In plain words**: This paper looks at patients admitted to hospitals in Uganda with bacterial infections and asks whether computer models can predict how long they will stay and whether they will die in hospital, using records that hospitals already collect. The models predicted length of stay fairly well, especially when trained on one study and tested on another, but predicting death was much less reliable across studies. The authors suggest the length-of-stay predictions could help hospitals plan beds and staff, while the death predictions need richer admission data and more testing before any clinical use.
- **Why it matters**: Hospitals in low- and middle-income countries often have limited beds and lab capacity, so tools that use routine records could support planning and antibiotic decisions. The mixed results on mortality are a useful caution that a model working in one study may not transfer to another.
- **Background needed**: - Length of stay (HLOS): number of days a patient stays in hospital.
- Inpatient mortality: share of admitted patients who die before discharge (11.0% here).
- Machine learning: algorithms that learn patterns from past records to make predictions; models named here include LightGBM, Random Forest and XGBoost.
- Cross-study validation: training a model on one dataset and testing it on a separate dataset, a stricter check of whether it generalises.
- Internal validation: splitting one dataset into training, validation and test portions.
- R², MAE, RMSE: measures of how closely predicted days match actual days (higher R² is better; lower MAE/RMSE is better).
- ROC-AUC and PR-AUC: measures of how well a model separates patients who die from those who survive; PR-AUC is more sensitive to rare outcomes.
- SHAP: a method that shows which input factors pushed a prediction up or down.
- Antimicrobial resistance: bacteria resisting antibiotics that would normally treat them. · level: intermediate

<details><summary>Original abstract</summary>

Background: Bacterial infectious syndromes impose substantial clinical and operational burdens on health systems in low- and middle-income countries (LMICs), where hospital capacity and diagnostic infrastructure are limited. Predicting hospital length of stay (HLOS) and inpatient mortality could improve clinical decision-making, resource allocation, and antimicrobial stewardship. Methods: We analysed clinical and microbiological records from 2,511 patients admitted to nine tertiary hospitals in Uganda between April 2020 and November 2025, enrolled in two studies: Data-Driven Infrastructure for Combating Antimicrobial Resistance in Uganda (DARING; n = 1,913) and Centres for Antimicrobial Optimisation Network (CAMO-Net; n = 598). Eight regression models predicted HLOS, while seven classification models predicted mortality. Evaluation included cross-study validation (training on DARING, testing on CAMO-Net) and internal validation using combined data split into training (70%), validation (15%), and test (15%) sets. SHapley Additive exPlanations (SHAP) identified influential predictors. Results: Median HLOS was 14.5 days (IQR 7-29), and inpatient mortality was 11.0% (277/2,511). LightGBM, Random Forest, XGBoost, and stacked regression consistently performed best for HLOS. LightGBM achieved the highest cross-study performance (R{superscript 2} = 0.72, MAE = 5.06 days, RMSE = 8.44 days), while Random Forest performed best internally (R{superscript 2} = 0.90, MAE = 2.93 days, RMSE = 5.67 days). Key predictors included admission ward, age, hospital, culture growth, and antimicrobial resistance. Mortality prediction was modest across studies, with logistic regression achieving the highest discrimination (ROC-AUC = 0.70, PR-AUC = 0.24). Internally, Balanced Random Forest performed best (balanced accuracy = 0.89, sensitivity = 0.86, specificity = 0.92, ROC-AUC = 0.96, PR-AUC = 0.89). Conclusions: Machine learning accurately predicted HLOS across studies, supporting hospital resource planning in LMICs. Mortality prediction showed limited cross-study generalisability, highlighting the need for richer admission data and external validation before clinical implementation.

</details>

## Econometrics and applied economics

Nothing notable this time.

## Economic theory

Nothing notable this time.

## Game theory and algorithmic economics

Nothing notable this time.

## Mathematical finance

Nothing notable this time.

## Financial markets

Nothing notable this time.

## Signal processing

Nothing notable this time.

## Audio and speech

Nothing notable this time.

## Control systems

Nothing notable this time.

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 0 | 0 | 0 |
| Differential geometry | 0 | 0 | 0 |
| Partial differential equations | 0 | 0 | 0 |
| Harmonic analysis | 0 | 0 | 0 |
| Complex analysis | 0 | 0 | 0 |
| Operator algebras and spectral theory | 0 | 0 | 0 |
| Algebra | 0 | 0 | 0 |
| Representation theory | 0 | 0 | 0 |
| Number theory | 0 | 0 | 0 |
| Algebraic geometry | 0 | 0 | 0 |
| Topology | 0 | 0 | 0 |
| Dynamical systems | 0 | 0 | 0 |
| Combinatorics | 0 | 0 | 0 |
| Numerical analysis | 0 | 0 | 0 |
| Logic and foundations | 0 | 0 | 0 |
| Mathematical physics | 0 | 0 | 0 |
| Optimization and control | 0 | 0 | 0 |
| Statistics theory | 0 | 0 | 0 |
| Statistical methods and applications | 0 | 0 | 0 |
| AI industry news | 39 | 29 | 5 |
| Model architectures and training | 0 | 0 | 0 |
| Machine learning theory | 0 | 0 | 0 |
| Large language models | 0 | 0 | 0 |
| Computer vision | 0 | 0 | 0 |
| Reinforcement learning | 0 | 0 | 0 |
| AI safety and alignment | 0 | 0 | 0 |
| Interpretability | 0 | 0 | 0 |
| AI for mathematics | 0 | 0 | 0 |
| Robotics and embodied AI | 0 | 0 | 0 |
| Security and cryptography | 0 | 0 | 0 |
| Algorithms and complexity | 0 | 0 | 0 |
| Programming languages and formal methods | 0 | 0 | 0 |
| Systems and networking | 0 | 0 | 0 |
| Human-computer interaction | 0 | 0 | 0 |
| Information theory | 0 | 0 | 0 |
| High-energy theory and gravity | 0 | 0 | 0 |
| Statistical physics | 0 | 0 | 0 |
| Condensed matter | 0 | 0 | 0 |
| Particle physics | 0 | 0 | 0 |
| Nuclear physics | 0 | 0 | 0 |
| Quantum information and computing | 0 | 0 | 0 |
| Optics and atomic physics | 0 | 0 | 0 |
| Fluids and plasma | 0 | 0 | 0 |
| Biological physics | 0 | 0 | 0 |
| Climate, atmosphere and Earth | 0 | 0 | 0 |
| Cosmology | 0 | 0 | 0 |
| Galaxies | 0 | 0 | 0 |
| Exoplanets and planetary science | 0 | 0 | 0 |
| High-energy astrophysics | 0 | 0 | 0 |
| Stars and the Sun | 0 | 0 | 0 |
| Chemical physics | 0 | 0 | 0 |
| Materials science | 0 | 0 | 0 |
| Soft matter and polymers | 0 | 0 | 0 |
| AI for chemistry and materials | 0 | 0 | 0 |
| Biochemistry | 38 | 33 | 2 |
| Pharmacology and drug discovery | 7 | 5 | 0 |
| Computational and systems biology | 153 | 148 | 2 |
| Neuroscience | 150 | 144 | 2 |
| Genetics and genomics | 54 | 49 | 2 |
| Cell and molecular biology | 94 | 90 | 2 |
| Immunology and microbiology | 127 | 120 | 2 |
| Cancer biology | 44 | 40 | 2 |
| Ecology and evolution | 100 | 94 | 2 |
| Plant biology | 16 | 13 | 2 |
| Bioengineering and synthetic biology | 54 | 47 | 2 |
| Mathematical biology (arXiv) | 0 | 0 | 0 |
| Epidemiology | 14 | 10 | 2 |
| Infectious diseases | 7 | 2 | 1 |
| Public and global health | 23 | 17 | 2 |
| Psychiatry and neurology | 32 | 29 | 2 |
| Oncology | 11 | 7 | 2 |
| Health informatics and medical AI | 16 | 12 | 2 |
| Econometrics and applied economics | 0 | 0 | 0 |
| Economic theory | 0 | 0 | 0 |
| Game theory and algorithmic economics | 0 | 0 | 0 |
| Mathematical finance | 0 | 0 | 0 |
| Financial markets | 0 | 0 | 0 |
| Signal processing | 0 | 0 | 0 |
| Audio and speech | 0 | 0 | 0 |
| Control systems | 0 | 0 | 0 |

<!-- {% endraw %} -->
