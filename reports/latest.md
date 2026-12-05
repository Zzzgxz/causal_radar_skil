# CausalRadar 日报 - 2026-12-05

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. Dr. SAM3: Towards Generalizable Text-Prompted 3D Medical Segmentation

- 作者：Sangwoo Youn, Xiaoke Huang, Joonhyuk Seo, Fei Xia, Alvaro A. Cardenas, Yuyin Zhou｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**4.87**
- 链接：https://arxiv.org/abs/2612.06248v1

> 命中：hit_scenario=['ads']

### 背景/问题
Text-prompted medical segmentation offers a simple interface: name a target and obtain its mask. However, even strong benchmark accuracy does not guarantee transfer: existing models, including medical adaptations of SAM3, degrade on external datasets or when computed tomography (CT) scans are preprocessed differently.

### 方法
However, even strong benchmark accuracy does not guarantee transfer: existing models, including medical adaptations of SAM3, degrade on external datasets or when computed tomography (CT) scans are preprocessed differently. SAM3, which adapts SAM3 to medical volumes by changing only its training and inference, not its architecture: training is rebalanced toward under-represented modalities and rare targets, and the model segments each slice independently or adds mask propagation between slices. On MedSegFM, the public five-modality benchmark used for training, the slice-wise model leads the evaluated models using public medical training data, with 77.8 mean semantic Dice and 40.5 mean instance F1.

### 实验/数据
However, even strong benchmark accuracy does not guarantee transfer: existing models, including medical adaptations of SAM3, degrade on external datasets or when computed tomography (CT) scans are preprocessed differently. On MedSegFM, the public five-modality benchmark used for training, the slice-wise model leads the evaluated models using public medical training data, with 77.8 mean semantic Dice and 40.5 mean instance F1. Without further fine-tuning, it attains the highest Dice among all evaluated text-prompted models on external CT and magnetic resonance datasets, and it segments organs in positron emission tomography, where training provides labels only for lesions, far more accurately than every baseline.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Its accuracy changes by only 2.1 Dice points across three CT intensity conversions, whereas baselines adapted on the same data lose up to 37.0.

### 2. A rotating black-hole mimicker at all spins: the black shell, its thermodynamics and its electromagnetic observables

- 作者：Ulf Danielsson, Suvendu Giri｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**4.87**
- 链接：https://arxiv.org/abs/2612.06195v1

> 命中：hit_scenario=['ads']

### 背景/问题
Testing whether the dark compact objects we observe are Kerr black holes requires concrete alternatives. The black shell, motivated by string theory, is one such horizonless black-hole mimicker.

### 方法
The multipole moments of the spacetime outside it are larger than those of a Kerr black hole with the same mass and spin, the quadrupole by $17\%$ at low spin, and they approach Kerr's in the extremal limit.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For a black shell spinning faster than about $χ=0.7$ and viewed at an inclination above about $55^\circ$, no Kerr black hole matches the shape of its ring within the precision forecast for space very-long-baseline interferometry.

### 3. Differentiable 3D Quantum Transport Beyond Potentials

- 作者：Eshwar R A, Shreyus Goutham Kumar｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**4.87**
- 链接：https://arxiv.org/abs/2612.06186v1

> 命中：hit_scenario=['ads']

### 背景/问题
The design variables of a nanoscale electron device are mostly material and geometric: layer thicknesses, alloy compositions and cross-sections. Gradient-based design therefore needs derivatives of the transmission with respect to these quantities, whereas existing differentiable transport solvers act on potentials or tight-binding matrix elements in one, two or atomistic dimensions.

### 方法
We develop a three-dimensional finite-volume NEGF solver whose transmission is differentiated exactly, as a discrete model, with respect to the effective-mass field, the cell widths and interface positions, the lead parameters and the device-lead coupling.

### 实验/数据
We develop a three-dimensional finite-volume NEGF solver whose transmission is differentiated exactly, as a discrete model, with respect to the effective-mass field, the cell widths and interface positions, the lead parameters and the device-lead coupling. Code and data are available at https://github.com/eshwarRA/diff-negf-3d

### 结果
In a resonant-tunnelling nanowire, optimising interface positions outperformed composition-only optimisation in all 20 paired runs.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Code and data are available at https://github.com/eshwarRA/diff-negf-3d

### 4. ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation

- 作者：Ziqi Ye, Zepeng Xin, Zhen Zou, Danfeng Li, Ziyang Gong, Hongruixuan Chen, Di Wang, Xiaoxing Hu 等｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.06315v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at $4096\times4096$ poses substantial spatial-conditioning and attention-memory bottlenecks.

### 方法
Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layouts, injecting regional category prompts and structural conditions into a pretrained multimodal flow-matching Transformer.

### 实验/数据
Its Memory-Efficient Regional Hybrid Attention (MERHA) decouples unmasked global visual context from spatially restricted regional text access, fusing both branches exactly via online log-sum-exp partition statistics without materializing dense joint masks. We also construct ControlEarth-4K, a dataset of 161,012 $4096\times4096$ EO images paired with dense semantic maps. These results establish controllable 4K synthesis as an effective data augmentation resource for Earth observation.

### 结果
With fixed real training sets, adding four times as many synthetic images improves all six evaluated downstream tasks under both in-domain and few-shot settings, and improves segmentation across four domain transfer directions.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our project homepage is available at https://conquer997.github.io/ControlEarth/.

### 5. Low-entanglement tensor-network reservoir computing with memory provided by width

- 作者：Ryo Sakai, Kohei Suzuki｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.06309v1

> 命中：hit_abstract=['CATE']

### 背景/问题
We treat the simulation of a quantum reservoir by matrix product density operators at small bond dimension $χ$ as a reservoir in its own right, not as an approximation of the original quantum reservoir, and call it the tensor-network reservoir computer (TNRC). The quantum reservoir is an Ising chain that receives the input at one end.

### 方法
未在摘要中明确给出。

### 实验/数据
We treat the simulation of a quantum reservoir by matrix product density operators at small bond dimension $χ$ as a reservoir in its own right, not as an approximation of the original quantum reservoir, and call it the tensor-network reservoir computer (TNRC).

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The bond dimension still matters: both the memory capacity and the information processing capacity grow with $χ$, although the latter remains below that of the echo state network.

### 6. MINDI: The Missing Instance Dimension in Visual Foundation Models

- 作者：Florent Chiaroni, Ola Ahmad｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.06304v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category.

### 方法
Modern visual foundation models have demonstrated remarkable semantic representation capabilities. We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities.

### 实验/数据
Extensive experiments across six diverse benchmarks (COCO, PASCAL VOC, Cityscapes, ADE20K, LVIS, and iSAID) demonstrate improved instance separability and successful transfer to unseen categories and visual domains, while retaining competitive semantic quality.

### 结果
Extensive experiments across six diverse benchmarks (COCO, PASCAL VOC, Cityscapes, ADE20K, LVIS, and iSAID) demonstrate improved instance separability and successful transfer to unseen categories and visual domains, while retaining competitive semantic quality. MINDI-L/16 substantially improves instance ARI over the original DINOv3-L/16 by 20.7 points on LVIS novel, whose vocabulary comprises 1,124 categories, all unseen during MINDI supervision.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Code will be made publicly available.

### 7. Gaia DR4 Reveals the Coplanarity of Giant-Planet Pairs

- 作者：Caleb Lammers, Juan I. Espinoza-Retamal, Joshua N. Winn｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.06296v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Planetary systems that formed in a common plane can become misaligned through planet-planet scattering, secular interactions, and other dynamical disruptions. Although compact systems of small planets are known to be coplanar in general, much less is known about the geometry of systems with multiple giant planets.

### 方法
Thus, despite the substantial eccentricities in many of these systems, giant-planet pairs tend to be well aligned, with lower mutual inclinations than predicted by some models of planet-planet scattering.

### 实验/数据
Here, we combine time-series astrometry from the Gaia mission's fourth data release with $15{,}000$ previously published radial-velocity measurements to constrain the mutual inclinations of $34$ giant-planet pairs.

### 结果
Giant planets are generally well-aligned: all $15$ planet pairs with measurement precision better than $10^\circ$ have $i_\mathrm{mut} < 25^\circ$.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Thus, despite the substantial eccentricities in many of these systems, giant-planet pairs tend to be well aligned, with lower mutual inclinations than predicted by some models of planet-planet scattering.

### 8. QAPT: Question-Aware Path Tracing for Vision-Language Models

- 作者：Jiahui Fan, Matthias Nießner｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.06237v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Vision-language models (VLMs) are widely applied and evaluated on rendered images inside embodied-AI or agentic loops, where they serve as a reward or critic model. Recently, physically based path tracing (PT) is increasingly adopted in such pipelines for higher-fidelity rendering, but at considerable sampling cost, especially for difficult light transports.

### 方法
Vision-language models (VLMs) are widely applied and evaluated on rendered images inside embodied-AI or agentic loops, where they serve as a reward or critic model. We propose QAPT, a question-aware PT pipeline that allocates samples with emphasis on the regions and path components that are most relevant to the question.

### 实验/数据
In evaluations on our controlled synthetic VQA dataset, QAPT achieves higher VLM accuracy than rendering and VLM acceleration baselines, using only 0.8 samples per pixel per frame on average.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
success rates and $\sim$1.6-2.8$\times$ end-to-end speedup, compared to other rendering baselines in two agentic scenarios.

### 9. Rescaling shapes the geometry and dynamics of learning in ReLU networks

- 作者：Pierrick Leroy, Marco Nurisso, Francesco Vaccarino｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.06200v1

> 命中：hit_abstract=['CATE']

### 背景/问题
The rescaling symmetry of neural networks with homogeneous activations partitions the parameter space into orbits of observationally equivalent configurations. Gradient flow then confines every trajectory to an invariant set $\mathcal{H}(c)$, a quadratic algebraic affine set fixed at initialization and indexed by the balance vector $c$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Among all invariant sets, the balanced $\mathcal{H}(0)$ is singled out as the most identifiable one and as the categorical quotient of the parameter space by the rescaling action.

### 10. Constructive Resurgence in Multi-well Systems: All Nonperturbative Physics from Perturbation Theory

- 作者：Gerald V. Dunne, Mustafa Türe, Mithat Ünsal｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06313v1

### 背景/问题
We show that for a multiwell quantum potential with $N$ different harmonic vacua, all nonperturbative effects can be decoded from perturbation theory by a simple and constructive algebraic procedure. Pairing $\hbar$ with the energy and the moduli parameters associated with the locations of the vacua gives $N-1$ quantum Riemann bilinear identities.

### 方法
未在摘要中明确给出。

### 实验/数据
This fact enables an algebraic algorithm to generate all nonperturbative data.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
This fact enables an algebraic algorithm to generate all nonperturbative data.

### 11. Quantum Geometric Bounds in Topological Matter from Calibrated Geometry

- 作者：Giandomenico Palumbo｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06307v1

### 背景/问题
Quantum geometric bounds constrain the quantum metric of Bloch bands through their topology and are well established for Chern and Euler bands in two dimensions, but they remain much less understood in three and higher dimensions. In this work, we show that calibrated geometry provides a natural framework for these bounds.

### 方法
In this work, we show that calibrated geometry provides a natural framework for these bounds. In three-dimensional chiral systems, we find that the Dixmier--Douady invariant bounds the quantum volume and that, in the minimal three-band model, the occupied projectors form a Berger sphere whose volume form is proportional to the tensor Berry curvature of the associated bundle gerbe. Our results establish calibrated geometry as a general tool for identifying quantum geometric bounds in topological matter.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our results establish calibrated geometry as a general tool for identifying quantum geometric bounds in topological matter.

### 12. Multi-circuit learning of a differentiable noise model and its identifiability from Fisher information

- 作者：Ryo Sakai, Yu Yamashiro｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06305v1

### 背景/问题
We present a method for learning a generic, device-wide Markovian noise model end-to-end from the counts of many structurally different circuits at once, since the output of a single circuit leaves such a model underdetermined. Every channel, attached to a qubit or a coupler, is a completely positive and trace-preserving map of a prescribed Kraus rank, and the circuits are simulated by a differentiable matrix product density operator.

### 方法
We present a method for learning a generic, device-wide Markovian noise model end-to-end from the counts of many structurally different circuits at once, since the output of a single circuit leaves such a model underdetermined. On Google's Quantum Virtual Machine, whose true noise is known, the model trained on many circuits of 10 qubits predicts held-out counts better than every single-circuit model in every comparison, and its mean total-variation distance to the true distributions is 7--16 times smaller than theirs. With families designed from this analysis, the data determine every direction of the model but one, apart from redundancies that change no prediction.

### 实验/数据
With families designed from this analysis, the data determine every direction of the model but one, apart from redundancies that change no prediction.

### 结果
On Google's Quantum Virtual Machine, whose true noise is known, the model trained on many circuits of 10 qubits predicts held-out counts better than every single-circuit model in every comparison, and its mean total-variation distance to the true distributions is 7--16 times smaller than theirs.

### 结论/启示（面向电商发券、定价、营销算法等应用）
At 16 qubits, the multi-circuit model again wins every comparison with the single-circuit models and recovers the coherent errors of the $CZ$ gates 4--9 times more accurately than they do, but it underestimates readout errors and idle relaxation.

### 13. A tensor is all you need: resolving quantum field theory to four loops and beyond

- 作者：S Abel, M Spannowsky, S Williams｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06299v1

### 背景/问题
We present tensor networks as a remarkably precise laboratory for studying quantum field theory, both within and beyond the perturbative regime. At weak coupling, we demonstrate that Hamiltonian simulation of elastic scattering in bi-scalar theories can recover dynamical observables that we compare with perturbation theory up to four-loop order.

### 方法
We present tensor networks as a remarkably precise laboratory for studying quantum field theory, both within and beyond the perturbative regime.

### 实验/数据
We present tensor networks as a remarkably precise laboratory for studying quantum field theory, both within and beyond the perturbative regime. At weak coupling, we demonstrate that Hamiltonian simulation of elastic scattering in bi-scalar theories can recover dynamical observables that we compare with perturbation theory up to four-loop order.

### 结果
At strong coupling we find close agreement with the Padé approximant to better than a percent level, beyond the range where the fixed-order expansion remains reliable.

### 结论/启示（面向电商发券、定价、营销算法等应用）
At strong coupling we find close agreement with the Padé approximant to better than a percent level, beyond the range where the fixed-order expansion remains reliable.

### 14. Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning

- 作者：Saman Motamed, Minghao Chen, Luc Van Gool, Iro Laina｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06293v1

### 背景/问题
Many visual question answering (VQA) tasks on video depend on how specific objects move, change and interact, such as which one moved, what hit it, how many landed in a basket, or whether what happened was physically plausible. A person could answer such questions from a clip that shows only the objects, with everything else blanked out.

### 方法
Is that enough for a video language model (VLM), and if not, what else does it need to see? Building on these findings, we propose HaloTok, a token pruning method that uses a small trained head to predict object locations, keeps those tokens with their halo, and drops all other patches before the vision encoder. Across both synthetic benchmarks and real videos from Perception Test, HaloTok performs comparably to the full-token models for both VLMs, with no significant loss in any setting, using about half the tokens and up to twice the training speed.

### 实验/数据
未在摘要中明确给出。

### 结果
We train two state-of-the-art VLMs, Qwen3-VL-8B and InternVL3.5-8B, on the training splits of both benchmarks with a single recipe, varying only which visual tokens they see. Across both synthetic benchmarks and real videos from Perception Test, HaloTok performs comparably to the full-token models for both VLMs, with no significant loss in any setting, using about half the tokens and up to twice the training speed.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Across both synthetic benchmarks and real videos from Perception Test, HaloTok performs comparably to the full-token models for both VLMs, with no significant loss in any setting, using about half the tokens and up to twice the training speed.

### 15. Universality of Entanglement Purification

- 作者：Allen Zang, Xinan Chen, Eric Chitambar, Martin Suchara, Tian Zhong｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06288v1

### 背景/问题
Entanglement purification protocols (EPPs) transform multiple noisy entangled states into fewer less noisy ones. EPPs are thus an essential primitive for resource state preparation in fault-tolerant quantum information processing.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
In contrast, for arbitrary pure target state and $n\ge 2,k\ge 1$, there always exist completely positive partial transpose-preserving (PPT) universal EPPs, as long as the input states have sufficiently high fidelity.

### 16. Local ground-state stability under distant perturbations and weak errors in long-range quantum systems

- 作者：Ángela Capel, Tim Möbus, Kai Schmidt-Brauns｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06286v1

### 背景/问题
We study how local ground-state measurements respond to distant perturbations and weak errors acting throughout a quantum spin system. For frustration-free Hamiltonians with sufficiently fast power-law decay, we prove polynomial stability under quantitative invertibility, local energy control and boundary control.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
If the total pair coupling per site is uniformly smaller than the on-site gap in the product representation, we obtain improved distance and error exponents, including linear dependence on the weak-error strength.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Applications include polarized long-range ferromagnets and entangled cluster ground states.

### 17. HeSIV: Heterogeneous System Identification from Videos

- 作者：Zhewen Zheng, Yuner Zhang, Chujun Tang, Koichiro Niinuma, Laszlo A. Jeni, Yizhou Zhao｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06279v1

### 背景/问题
Visual system identification fits a physical model to motion observed in video, but real scenes contain spatially varying materials, while learned constitutive models are fitted with one set of weights or one code per scene or object. HeSIV instead fits one code per particle under one frozen pretrained constitutive model, through a differentiable Material Point Method, from a start screened among 32 pretrained codes, without assigning a material family to any region.

### 方法
Visual system identification fits a physical model to motion observed in video, but real scenes contain spatially varying materials, while learned constitutive models are fitted with one set of weights or one code per scene or object. HeSIV instead fits one code per particle under one frozen pretrained constitutive model, through a differentiable Material Point Method, from a start screened among 32 pretrained codes, without assigning a material family to any region. One frozen model and one fitting recipe fit all 14, across five material families, to an observed Chamfer distance of 0.073-0.280 x 10^3 mm^2, below an adapted OmniPhysGS on all 14.

### 实验/数据
Without any family label, the fitted fields are below MOSIV, which is given each object's family, in observed and future error on seven of the fourteen trajectories, and the per-particle fit has a lower future error than both one-code fields, the screened start and a shared fit, on 13 of 14.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
On PAC-NeRF, without its family annotation, HeSIV has the lowest mean Chamfer distance.

### 18. Regularity of intermediate ideals between powers of edge ideals

- 作者：L. A. Dupont García, J. Martínez-Bernal｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06271v1

### 背景/问题
Minh and Vu conjectured that adjoining minimal generators of the symbolic power $I^{(q)}$ to the power $I^q$ of an edge ideal $I$ does not change the Castelnuovo--Mumford regularity. We disprove this conjecture: the regularity can increase by an unbounded amount, even on a fixed graph with six vertices, the fewest possible.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
We disprove this conjecture: the regularity can increase by an unbounded amount, even on a fixed graph with six vertices, the fewest possible.

### 结论/启示（面向电商发券、定价、营销算法等应用）
In contrast, we prove rigidity for disjoint unions of cliques.

### 19. Automatic Data Parallel Rendering using ANARI Auto-Splitting

- 作者：Stefan Zellmann, Serkan Demirci, Milan Jaros, Andrea Paris, Jefferson Amstutz, Alper Sahistan, Ugur Güdükbay, Valerio Pascucci 等｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06267v1

### 背景/问题
One of the dominant challenges in sci-vis rendering is the size of data, in particular so when rendering is supposed to be done on GPUs. The typical approach to bypass the memory limit of a single GPU is to perform data-parallel rendering--typically via MPI--but doing this comes with non-trivial requirements for both the apps and their users.

### 方法
The typical approach to bypass the memory limit of a single GPU is to perform data-parallel rendering--typically via MPI--but doing this comes with non-trivial requirements for both the apps and their users. In this paper, we propose an approach that--by exploiting several useful properties of the ANARI API--allows an ANARI back-end to perform transparent data parallel multi-GPU rendering where all data partitioning and data-parallel rendering happen on the back end, but in a fully automatic way; i.e., without the app having to do anything to make this happen.

### 实验/数据
One of the dominant challenges in sci-vis rendering is the size of data, in particular so when rendering is supposed to be done on GPUs. The typical approach to bypass the memory limit of a single GPU is to perform data-parallel rendering--typically via MPI--but doing this comes with non-trivial requirements for both the apps and their users. In this paper, we propose an approach that--by exploiting several useful properties of the ANARI API--allows an ANARI back-end to perform transparent data parallel multi-GPU rendering where all data partitioning and data-parallel rendering happen on the back end, but in a fully automatic way; i.e., without the app having to do anything to make this happen.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
This allows an app the get all the benefits of GPU rendering while still being able to pretend it was just talking to a single--but much larger--GPU.

### 20. Lexicographic amplification for directed hypergraphs

- 作者：Sepehr Hajebi｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06264v1

### 背景/问题
An $r$-digraph consists of finitely many vertices and arcs, where each arc is an ordered $r$-tuple of pairwise distinct vertices. We prove an amplification theorem for $r$-digraphs, asserting (roughly) that for every integer $r\geq 3$, there are arbitrarily large $r$-digraphs with subpolynomial independence number that agree with lexicographic powers of a single arc on every small subdigraph (whereas each such power as a whole has polynomial-size independent sets -- hence the "amplification").

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
This innocent-looking theorem, applied as a black box, resolves a number of open problems concerning polynomial growth of variants of Ramsey numbers; namely, it yields: (1) A proof of a conjecture due to Conlon, Fox, Gunby, He, Mubayi, Suk, Verstraëte, and Yu that characterizes, for each $r\geq 3$, the $r$-uniform hypergraphs $H$ for which the off-diagonal Ramsey number $R(H,n)$ is polynomial in $n$, and in fact a proof of a stronger conjecture due to He and Nie that characterizes polynomial growth of hypergraph Erdős-Rogers functions for all uniformities $r\geq 3$; (2) A disproof of the multicolor Erdős-Hajnal conjecture for every number of colors at least three, along with a characterization of all true instances for every number of colors at least four; and (3) A disproof of the directed Erdős-Hajnal conjecture due to Harutyunyan, McDiarmid, and Puig i Surroca (already for the cyclic triangle), and of a stronger conjecture due to Harutyunyan, Le, Newman, and Thomassé, that the dichromatic number of digraphs with no cyclic triangle is polynomially bounded by their independence number.

### 21. PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers

- 作者：Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis, Sadhana Kumaravel, Danish Contractor｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06258v1

### 背景/问题
Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g.

### 方法
Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). We analyze 11 IF benchmarks to identify gaps in what they test and instantiate a shared suite of 78 constraint types from the instructions for comparison on a common scale. On the 1,300 items outside Unsolvable, the best frontier model scores .37 and the best local model scores .25 STRICT (items passing all verifiers), compared with .70-.95 on existing benchmarks, and models fail most on the gap splits.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We release the benchmark and verifiers under the Apache 2.0 license at https://github.com/IBM/PLAIDEval.

### 22. Pointed Hopf algebras over non-abelian groups with decomposable braidings, II

- 作者：Iván Angiono, Omar Steven Gutiérrez｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06253v1

### 背景/问题
We describe all finite-dimensional pointed Hopf algebras over non-abelian groups whose infinitesimal braiding is one of two Yetter-Drinfeld modules related by the Weyl groupoid; each of them decomposes as the sum of two simple objects, the one attached to the transpositions of $\mathbb{S}_3$ and a two-dimensional one, and its Nichols algebra has dimension $2304$. We give a minimal presentation by generators and relations of the corresponding Nichols algebras and show that the Andruskiewitsch-Schneider Conjecture holds for these pointed Hopf algebras.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
Finally, we compute all the liftings, and prove that all of them are cocycle deformations of the corresponding bosonizations.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Finally, we compute all the liftings, and prove that all of them are cocycle deformations of the corresponding bosonizations.

### 23. GLANCE: Global-Local Alignment of Neural and Contextual Embeddings for Brain-Language Sentence Retrieval

- 作者：Mehrnaz Asadi, Parsa Razmara, Saba A. Farahani, S. Alireza Seyyed Mousavi, Hung Cao, Amir M. Rahmani, Terence D. Sanger｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06225v1

### 背景/问题
Identifying heard language from neural activity requires models that align distributed, time-varying brain signals with linguistic representations. We introduce GLANCE (Global-Local Alignment of Neural and Contextual Embeddings), a framework for sentence retrieval from stereo-electroencephalography (sEEG) recorded during naturalistic movie viewing.

### 方法
Identifying heard language from neural activity requires models that align distributed, time-varying brain signals with linguistic representations. We introduce GLANCE (Global-Local Alignment of Neural and Contextual Embeddings), a framework for sentence retrieval from stereo-electroencephalography (sEEG) recorded during naturalistic movie viewing.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These findings support global-local embedding alignment for retrieving heard sentences from intracranial activity during naturalistic movie viewing.

### 24. Lattice automorphisms and the weaving of Gaussian Gabor frames: a research announcement

- 作者：Markus Faulhuber, Costanza Lazzeri｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06218v1

### 背景/问题
Bemrose, Casazza, Gröchenig, Lammers, and Lynch asked whether Gabor frames over a common lattice generated by rotated dilated Gaussian windows are always woven. We answer this question negatively and show that the automorphisms of the lattice govern the answer.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Conversely, if the choice of window is constant along the direction fixed by the automorphisms, then weaves of Gaussian Gabor frames are frames with uniform bounds whenever the density exceeds the number of windows, rational or not.

### 25. Minkowski inequality for surfaces

- 作者：Junfang Li, Xiaolong Li｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06212v1

### 背景/问题
We prove that every smooth closed embedded surface $Σ\subset\mathbb R^3$, of arbitrary genus and possibly disconnected, satisfies $\bigl(\int_Σ|H|\,dA\bigr)^2-16π|Σ|\ge\bigl(\int_ΣH^-\,dA\bigr)^2$, where $H$ is the mean curvature, computed with each component oriented by the outward normal of the domain it bounds, and $H^-$ is its negative part. In particular $\bigl(\int_Σ|H|\,dA\bigr)^2\ge16π|Σ|$, with equality only for round spheres.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We give an application to Penrose-type inequalities.

### 26. What a Full Patch Can Tell Us About a Sparse Transcoder: Native readout responses from local slopes to donor replacement

- 作者：Rafał Wrona｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06206v1

### 背景/问题
In Gemma-3-270M we replaced one MLP input of a recipient prompt with that of its donor and measured the change in a pronoun logit margin. A public sparse transcoder predicted that change with relative RMS error 0.101.

### 方法
We varied the edit size in 29 signal-qualified model-layer-readout cells from five FP32 checkpoints, keeping layer, prompts and downstream computation fixed.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
With a center from unlabelled task prompts, native neurons won in two of five cells and three differences were unresolved.

### 27. Compose: Orchestrating Coding Agents for Large-Scale Multi-Repository Code Migrations

- 作者：Pantazis Deligiannis, Rahee Ghosh Peshawaria, Gabriela Martinez Sanchez, Galen Hunt｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06202v1

### 背景/问题
Code migrations recur as platforms, dependencies, and architectural requirements change, and they are costly in legacy code. When each owning team migrates its own code, teams repeat the same reasoning, implementation, and validation, and the migration is complete only when every team finds time for it among its other work.

### 方法
We present Compose, an agentic system for centralized coordination of code migrations.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The 4,036 edit occurrences formed 11 edit groups.

### 28. Impossibility of PKE from Quantum Random Oracles via a Strong Aaronson-Ambainis Simulation Theorem

- 作者：Alper Cakan, Dakshita Khurana, Kabir Tomer｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06198v1

### 背景/问题
We prove that public-key encryption (PKE) with classical keys cannot exist in the quantum-accessible random oracle model (QROM), even with imperfect correctness, even if all algorithms make quantum queries and ciphertexts are quantum. Prior barriers to PKE in the QROM either only applied to restricted settings where certain honest parties make classical queries, or only applied to schemes with perfect correctness, leaving open the possibility of realizing PKE with (even negligible) correctness errors in the QROM.

### 方法
We prove that public-key encryption (PKE) with classical keys cannot exist in the quantum-accessible random oracle model (QROM), even with imperfect correctness, even if all algorithms make quantum queries and ciphertexts are quantum.

### 实验/数据
To prove this impossibility, we establish a stronger version of the Aaronson-Ambainis (AA) simulation conjecture.

### 结果
We improve the simulator's query bound to $\mathsf{poly}(q,1/\varepsilon,\log(1/δ))$ while preserving the same approximation guarantee. We obtain this improvement by proving the strong query-weight conjecture of Blanc, Docter, Strassle, and Tan (FOCS 2026), who showed that their conjecture implies this bound.

### 结论/启示（面向电商发券、定价、营销算法等应用）
We obtain this improvement by proving the strong query-weight conjecture of Blanc, Docter, Strassle, and Tan (FOCS 2026), who showed that their conjecture implies this bound.

### 29. Gaia Data Release 4. Content and Properties

- 作者：Gaia Collaboration, A. G. A. Brown, A. Vallenari, J. Sahlmann, J. H. J. de Bruijne, T. Prusti, F. Arenou, C. Babusiaux 等｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06191v1

### 背景/问题
We present Gaia DR4, consisting of astrometry, photometry, radial velocities, and astrometric, photometric, and spectroscopic time series data for 2.8 billion sources brighter than G~23. A high-quality curated subset of 2 billion sources is included.

### 方法
We present Gaia DR4, consisting of astrometry, photometry, radial velocities, and astrometric, photometric, and spectroscopic time series data for 2.8 billion sources brighter than G~23.

### 实验/数据
We present Gaia DR4, consisting of astrometry, photometry, radial velocities, and astrometric, photometric, and spectroscopic time series data for 2.8 billion sources brighter than G~23. This summary of Gaia DR4 is aimed at orienting the user toward the data products of interest to their science case. The raw data collected by Gaia during the first 66 months of the survey have been processed by the Gaia Data Processing and Analysis Consortium.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Gaia DR4 is the nominal mission release and the first to contain all data products originally foreseen, along with new products: astrometry and photometry in selected crowded fields; a deeper analysis of the immediate surroundings of each source; and images of diffuse light around bright stars.

### 30. Accelerating Bayesian inference of GWTC-4.0 with GPU-native samplers

- 作者：Thomas C. K. Ng, Robin Chan, Thibeau Wouters, Metha Prathaban, Samson H. W. Leong, Ben Y. O. Xu, Charmaine Wong, Harsh Narola 等｜年份：2026｜发布时间：2026-12-03｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.06190v1

### 背景/问题
Next-generation gravitational-wave observatories will detect orders of magnitude more signals than current detectors. At this scale, parameter estimation with existing pipelines would become a bottleneck, as it takes hours to days per event.

### 方法
We test four of these samplers in Jim on 150 binary-black-hole events from GWTC-4.0, using the full likelihood with the precessing, higher-multipole waveform model IMRPhenomXPHM. We also identify what limits the speedup for GPU-native samplers and how future samplers could overcome it.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
This makes it a promising route to parameter estimation for next-generation observatories.
