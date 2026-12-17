# CausalRadar 日报 - 2026-12-17

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. Co-Design Games: Strategic Interaction in Compositional, Multi-Objective, Multi-Stakeholder Design

- 作者：Yujun Huang, Meshal Alharbi, Gioele Zardini｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.27225v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Engineered systems such as mobility networks, power systems, ports and data centers are designed by several companies or teams, each choosing some components and pursuing its own goals. Monotone co-design models such a system as an interconnection of design problems, with a single designer interested only in system-level performance.

### 方法
Monotone co-design models such a system as an interconnection of design problems, with a single designer interested only in system-level performance.

### 实验/数据
Engineered systems such as mobility networks, power systems, ports and data centers are designed by several companies or teams, each choosing some components and pursuing its own goals.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The results indicate that the design that a system reaches depends on who designs each component, on what the parties want and on the auxiliary strategy.

### 2. Segmenting What Isn't There: Local Evidence Gating for Absent-Target Hallucination in Medical Segmentation

- 作者：Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Ardalan Aryashad, Parsa Razmara, Seyedarmin Azizi｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.27097v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Text-prompted medical segmenters return a mask for a named target, but they are evaluated only on targets that are present. In clinical use, such as querying every finding on a report template, many requested targets are absent, and any returned mask is a false finding.

### 方法
All four segmenters we evaluate, from four model families, produce a mask for 32-90% of absent findings, and their built-in presence mechanisms do not prevent this. We propose LEGate, a gate that needs no access to the segmenter's weights or features: it keeps a mask only if the patch-level evidence for the target exceeds a threshold predicted from the prompt alone.

### 实验/数据
We introduce MedAbsent, a benchmark built from 11 public datasets in 7 imaging modalities, with four categories of absent prompt: an absent finding, a similar-looking finding, the correct finding on the wrong side, and a target from another modality. Trained once, LEGate reduces absent-finding hallucination by 3.3-4.8$\times$ on all four segmenters (mean over datasets) at a mean cost of 0.1-1.3 Dice points, and achieves lower absent-finding hallucination than every baseline we evaluated, including the same encoder with a whole-image threshold. On three external datasets, it reduces wrong-modality hallucination to 4.6%, compared with 65.1% for the segmenter's own presence check, while same-modality absent findings at new sites remain harder.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
On three external datasets, it reduces wrong-modality hallucination to 4.6%, compared with 65.1% for the segmenter's own presence check, while same-modality absent findings at new sites remain harder.

### 3. Depth-Size Tradeoffs for the Walsh-Hadamard Transform

- 作者：Lixi Ye｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27217v1

### 背景/问题
The Walsh-Hadamard transform of order $N=2^n$ is a Kronecker power, and the classical algorithm computes it with $d$ layers of $N^{1+1/d}$ wires each when $d$ divides $n$. We show that linear circuits of depth $d$ need far fewer wires: $d^{O(1)}N^{1+O(1/d^2)}$ suffice, with integer coefficients.

### 方法
未在摘要中明确给出。

### 实验/数据
It is optimal for an explicit zero-one matrix of every order over all fields at once, and, with the constant of the Walsh-Hadamard matrix, for generic matrices in every characteristic. Every batch of operations is triggered by the rising edge of a control bit; the control bits are borrowed from the data, computed recursively, and restored by an identity of Whitehead; and the tail of the binomial distribution pays for the long paths.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For a fixed number of factors of growing order, we determine the order of the excess exponent as well.

### 4. Conformal uniformization of the CLE carpet

- 作者：Juhan Aru, Philémon Bordereau, Steffen Rohde, Brent Werness｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27200v1

### 背景/问题
For $8/3 < κ\leq 4$, $\mathrm{CLE}_κ$ is a random collection of loops giving a geometric description of scaling limits of several 2D statistical mechanics models at criticality. The set of points that do not lie inside any loop forms a Sierpiński carpet, i.e.

### 方法
For $8/3 < κ\leq 4$, $\mathrm{CLE}_κ$ is a random collection of loops giving a geometric description of scaling limits of several 2D statistical mechanics models at criticality. We identify two key conditions: the square summability of the diameters of the loops $(\ell_i)_{i \geq 1}$, and a new local analogue of it.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The local condition is then obtained by exploring the CLE around a fixed point.

### 5. Data-Free Training of Neural Network Subgrid-Scale Models via Online Optimization of the Germano Identity

- 作者：Tom Hickling, Justin Sirignano, Jonathan MacArt｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27198v1

### 背景/问题
This paper works towards addressing two challenges in large-eddy simulation (LES) subgrid-scale (SGS) modeling: (i) how to scale machine learning (ML) SGS models to high Reynolds numbers when generating direct numerical simulation (DNS) training data is computationally intractable, and (ii) how to stabilize dynamic SGS models without \emph{ad hoc} clipping or averaging. We propose online Germano learning (oGL), a new numerical method for calibrating closure models with a nonlinear dependence on their parameters (including, but not limited to, neural network-based ML-SGS models).

### 方法
This paper works towards addressing two challenges in large-eddy simulation (LES) subgrid-scale (SGS) modeling: (i) how to scale machine learning (ML) SGS models to high Reynolds numbers when generating direct numerical simulation (DNS) training data is computationally intractable, and (ii) how to stabilize dynamic SGS models without \emph{ad hoc} clipping or averaging. We propose online Germano learning (oGL), a new numerical method for calibrating closure models with a nonlinear dependence on their parameters (including, but not limited to, neural network-based ML-SGS models). For such models, existing dynamic methods cannot easily be used, and exactly minimizing the Germano identity error at every timestep would be computationally expensive.

### 实验/数据
This paper works towards addressing two challenges in large-eddy simulation (LES) subgrid-scale (SGS) modeling: (i) how to scale machine learning (ML) SGS models to high Reynolds numbers when generating direct numerical simulation (DNS) training data is computationally intractable, and (ii) how to stabilize dynamic SGS models without \emph{ad hoc} clipping or averaging. We propose online Germano learning (oGL), a new numerical method for calibrating closure models with a nonlinear dependence on their parameters (including, but not limited to, neural network-based ML-SGS models). oGL optimizes the model parameters online, taking inexpensive stochastic gradient steps on the instantaneous Germano error as the simulation advances, using only the current resolved velocity field, so that they converge towards a minimizer of the Germano error's time average.

### 结果
In forced homogeneous isotropic turbulence and wall-resolved channel flow, results for local-equilibrium eddy viscosity models are broadly consistent with the dynamic Smagorinsky model, and an anisotropic oGL-trained model outperforms all classical models tested in isotropic turbulence.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The new methodology represents a promising direction for both reducing the data-dependency of ML-SGS models and extending the applicability of the dynamic modeling approach.

### 6. Disproving the PPT$^k$ Conjecture for Every $k$: No Fixed Power Breaks Entanglement for All PPT Channels

- 作者：Tomás Correia, Islam Faisal｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27195v1

### 背景/问题
One iteration of a positive partial transpose (PPT) channel destroys all distillable entanglement. According to the PPT$^k$ conjecture, $k$ iterations destroy all entanglement.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For fixed $k$, this order is optimal.

### 7. Counting Lattice Rectangles in $n^{o(1)}$ Bit Operations

- 作者：Dmitry Babichev, Tatiana Shpakova｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27194v1

### 背景/问题
Let $F(n)$ count all rectangles whose corners lie on a square grid of $n\times n$ points, including squares and tilted rectangles. We give a deterministic algorithm that computes one value from the binary expansion of $n$ in at most $2^{(9\sqrt6/2+o(1))\log_2 n/\sqrt{\log_2\log_2 n}}$ bit operations.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The algorithm finds and verifies the finite identities it uses.

### 8. All about entanglement cost

- 作者：Marco Parentin, Ray Ganardi｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27193v1

### 背景/问题
The entanglement cost of a bipartite state is the minimum rate of Bell pairs per copy needed to prepare many copies of it under a set of allowed operations. Considering local operations and classical communication (LOCC) and operations that completely preserve states with positive partial transpose (PPT), we prove that a correlated catalyst of arbitrary dimension can never improve the cost in the standard setting of asymptotically vanishing error.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
Considering local operations and classical communication (LOCC) and operations that completely preserve states with positive partial transpose (PPT), we prove that a correlated catalyst of arbitrary dimension can never improve the cost in the standard setting of asymptotically vanishing error.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The results follow from a surprising connection between smoothed and broadcast regularizations of entanglement measures.

### 9. Two-way quantum and secret-key capacities of bosonic channels

- 作者：Stefano Pirandola, Matthew Barber, Leonardo Banchi, Gaetana Spedalieri｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27191v1

### 背景/问题
We reduce the two-way quantum and secret-key capacities of arbitrary memoryless bosonic channels to state distillation. Under a mean photon constraint the capacities are the suprema of distillable entanglement and distillable key over outputs from purifications of admissible inputs.

### 方法
For Gaussian channels, Gaussian inputs are optimal at fixed first and second moments, and equally squeezed pairs approach the unrestricted rates. For quantum and private bosonic communication, one can therefore approach capacity by repeating one preparation and deferring all classical communication until after transmission.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For quantum and private bosonic communication, one can therefore approach capacity by repeating one preparation and deferring all classical communication until after transmission.

### 10. On the Erdős matching conjecture and its rainbow version

- 作者：Zhi Ling｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27190v1

### 背景/问题
We prove the rainbow Erdős matching conjecture (REMC) whenever $k+t$ is sufficiently large. We show that there is an absolute constant $K$ such that for all integers $k,t\ge2$ with $k+t\ge K$ and all $n\ge kt$, if $\mathcal{F}_1,\ldots,\mathcal{F}_t\subseteq\binom{[n]}k$ have no rainbow matching, then $\min_i|\mathcal{F}_i|\le\max\{\binom{kt-1}k,\binom nk-\binom{n-t+1}k\}$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
As a consequence, both conjectures hold for all but finitely many triples $(n,k,t)$.

### 11. Fourier matrices of square-free order may have singular principal submatrices

- 作者：Andrei Caragea, Dae Gwan Lee, Romanos Diogenes Malikiosis, Götz Pfander｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27187v1

### 背景/问题
We construct a singular $29\times 29$ principal submatrix of the Fourier matrix of order $210 = 2 \cdot 3 \cdot 5 \cdot 7$ and thereby disprove the conjecture that all principal minors of Fourier matrices of square-free order are nonzero.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We construct a singular $29\times 29$ principal submatrix of the Fourier matrix of order $210 = 2 \cdot 3 \cdot 5 \cdot 7$ and thereby disprove the conjecture that all principal minors of Fourier matrices of square-free order are nonzero.

### 12. Nonlocal integrable equations from string worldsheet symmetries

- 作者：Ilmar Gahramanov, Ali Pazarci｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27183v1

### 背景/问题
The nonlinear Schrödinger equation has one local and three nonlocal reductions. We show that all four come from one complexified string sigma model on $\mathbb R_t\times S^3$.

### 方法
We show that all four come from one complexified string sigma model on $\mathbb R_t\times S^3$.

### 实验/数据
The nonlinear Schrödinger equation has one local and three nonlocal reductions.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
After the Pohlmeyer reduction eight fixed sets give eight reductions of the complex sine-Gordon equation, and several appear to be new.

### 13. Clique Aggregation in Hereditary Graph Classes

- 作者：Romain Bourneuf, Alex Crane, Dylan McKellips, Blair D. Sullivan, Stéphan Thomassé｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27179v1

### 背景/问题
The enumeration of all maximal cliques in a graph is a classic and well-studied algorithmic primitive, but any approach is inherently limited by the existence of graphs for which the number of maximal cliques is exponential. Recently, Alon et al.

### 方法
The enumeration of all maximal cliques in a graph is a classic and well-studied algorithmic primitive, but any approach is inherently limited by the existence of graphs for which the number of maximal cliques is exponential. [VLDB 2026] proposed a relaxation called clique aggregation.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Several results, including those for biclique aggregation and bounded VC-dimension, also extend to stronger notions of aggregation.

### 14. Directed 4-Cycle Decompositions of Eulerian Bipartite Tournaments

- 作者：Danni Li, Bin Wang｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27174v1

### 背景/问题
Brualdi and Shen [\emph{J. Combin.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
As a consequence of our asymptotic result, we show that for sufficiently large $n$, every Eulerian tournament on $n$ vertices admits a packing of directed $4$-cycles covering all but $o(n^2)$ arcs.

### 15. InstantProtect: Zero-Shot Facial Privacy Protection via Identity-Anchored Dual Guidance

- 作者：Dong Han, Yong Li, Joachim Denzler｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27171v1

### 背景/问题
Facial Recognition (FR) technology is widely used in large-scale image retrieval systems, which allow users to upload facial photos and retrieve a vast amount of online contents related to that individual. This technology not only infers identity but may also expose users' digital footprints (such as social media activities, private photos, and news reports), thereby raising serious privacy concerns.

### 方法
Latent ID-Shifting Guidance (LISG) generates robust adversarial samples with target identity by manipulating the diffusion process of a latent diffusion model.

### 实验/数据
Facial Recognition (FR) technology is widely used in large-scale image retrieval systems, which allow users to upload facial photos and retrieve a vast amount of online contents related to that individual. Our experiments demonstrate that InstantProtect achieves competitive protection performance with transferability across various FRs, flexibility in impersonation of arbitrary identity and high-speed image generation compared with the state-of-the-arts. All images used in this work are from public datasets.

### 结果
Our experiments demonstrate that InstantProtect achieves competitive protection performance with transferability across various FRs, flexibility in impersonation of arbitrary identity and high-speed image generation compared with the state-of-the-arts.

### 结论/启示（面向电商发券、定价、营销算法等应用）
All images used in this work are from public datasets.

### 16. You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models

- 作者：Haodong Li, Shaoteng Liu, Wei Huang, Tianyu Wang, Chongjian Ge, Shuai Yang, Chenzhi Liu, Zanyi Wang 等｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27170v1

### 背景/问题
Recent advances in world action models (WAMs) have reduced the time spent on future imagination at inference. Yet many of these methods still retain iterative action denoising, which is becoming a major bottleneck of WAMs' inference efficiency.

### 方法
Recent advances in world action models (WAMs) have reduced the time spent on future imagination at inference. It retains the architecture, task conditioning, and non-action training objectives, without relying on teacher distillation or additional critic models. On LIBERO and RoboTwin 2.0, L1FT matches or exceeds all three models' original multi-step success rates with one-pass action prediction.

### 实验/数据
未在摘要中明确给出。

### 结果
On RoboTwin 2.0, it improves success over native one-step denoising by 22.2, 57.4, and 24.6 percentage points, respectively, and achieves 3.3$\sim$4.3$\times$ speedups over the original multi-step policies.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Project page: https://haodong2000.github.io/L1FT.

### 17. Spin coherent eigenstates in anisotropic Heisenberg models

- 作者：Felix Gerken, Thore Posske｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27165v1

### 背景/问题
Eigenstates of quantum magnets are generically highly entangled and evade simple descriptions. However, certain models accommodate eigenstates that factorize into individual spin states.

### 方法
However, certain models accommodate eigenstates that factorize into individual spin states. We present a classification of such product eigenstates in Heisenberg models with anisotropic exchange, including XXZ and Dzyaloshinskii-Moriya interactions such that the model retains its $U(1)$ rotational symmetry. Both cases can be embedded in the framework of Temperley-Lieb algebras.

### 实验/数据
We extend earlier results for uniform spin-$1/2$ systems to systems with non-uniform interactions, magnetic fields and mixed representations of arbitrary spin.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Examples include the highly degenerate nullspace of XX models but also frustrated systems, like the triangular and the kagome lattice or the fractal Sierpinski triangle, with product eigenstates in the ground space.

### 18. The full four-loop contribution to the pressure of cold and dense QCD

- 作者：Aapeli Kärkkäinen, Pablo Navarrete, Mika Nurmela, Risto Paatelainen, York Schröder, Kaapo Seppänen｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27160v1

### 背景/问题
We evaluate all four-loop vacuum diagrams contributing to the pressure of a general $\mathrm{SU}(N_c)$ gauge theory with an arbitrary number of massless fermion flavors $N_f$ at zero temperature and equal nonzero chemical potentials. The calculation is performed using a combination of analytic and numerical techniques tailored to multi-loop finite-density perturbation theory.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
This completes the first new order in the weak-coupling expansion of the pressure since the three-loop calculation of Freedman and McLerran in 1977, thereby advancing the first-principles description of Quantum Chromodynamics into a regime where conventional lattice methods are hindered by the sign problem.

### 19. Minimal dynamical degrees on projective hyper-Kähler manifolds

- 作者：Gebhard Martin, Giacomo Mezzedimi｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27159v1

### 背景/问题
We determine the minimal first dynamical degrees $>1$ of birational automorphisms of complex projective hyper-Kähler manifolds in all four known deformation types. Along the way, we study the unique $(U \oplus A_4)$-polarized ${\rm OG}6$-manifold and we investigate new dynamical degrees in positive characteristics arising from supersingular abelian surfaces with minimal entropy.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Along the way, we study the unique $(U \oplus A_4)$-polarized ${\rm OG}6$-manifold and we investigate new dynamical degrees in positive characteristics arising from supersingular abelian surfaces with minimal entropy.

### 20. Classification of Delaunay-type solutions to higher-order fractional Yamabe equations

- 作者：João Henrique Andrade, Azahara DelaTorre, Tobias König, Jesse Ratzkin, Juncheng Wei, Hui Yang｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27151v1

### 背景/问题
We classify all positive solutions of the critical fractional Yamabe equation on the punctured Euclidean space with a nonremovable singularity at the origin, in every dimension and for every order below half the dimension. Every such solution is either homogeneous or of Delaunay type, with a nonconstant periodic profile in the logarithmic radius.

### 方法
To establish the classification at noninteger orders above one, we develop two rigidity arguments. The second argument also excludes nonperiodic solutions that approach a periodic orbit along a sequence of translations.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The second argument also excludes nonperiodic solutions that approach a periodic orbit along a sequence of translations.

### 21. Not All Pairs Need All Correspondences: Correspondence-Adaptive Budgets with Calibrated Risk for Robust Point Cloud Registration

- 作者：Aleix Francia Albert, Neil De La Fuente｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27150v1

### 背景/问题
Robust 3D point cloud registration spends much of its runtime building compatibility structures over large correspondence sets. When the correspondences are sorted by geometric consistency, many pairs can be registered from a short prefix, although the required number of correspondences varies from pair to pair.

### 方法
We propose Correspondence-Adaptive Budgets (CAB), a plug-and-play wrapper around existing estimators that chooses the budget for each pair.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Over all 72 conditions, the highest realized risk is 0.62%.

### 22. Soft-photon resummation with leading-logarithmic collinear accuracy to all orders

- 作者：Alan Price｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27148v1

### 背景/问题
Precision QED calculations of demonstrated logarithmic accuracy are needed across high-energy physics and are particularly important for future $e^+e^-$ colliders. The most accurate results are typically obtained by means of soft-photon resummation and fixed-order matching using the method of Yennie, Frautschi and Suura.

### 方法
We propose a technique to include leading collinear corrections in these calculations to all orders. We also develop a framework to demonstrate the precision of the result through numerical limiting procedures, using analytic closed-form expressions for moments of the radiated energy and its angular distribution as benchmark observables.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The test reproduces the calculated leading-logarithmic error of the existing soft-photon resummation and shows that it vanishes once the collinear logarithms are included.

### 23. The $1$-nullity of Sasakian manifolds and the Blair--Gouli-Andreou conjecture

- 作者：Beniamino Cappelletti-Montano, Antonio De Nicola｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27147v1

### 背景/问题
We investigate the Blair--Gouli-Andreou conjecture on the $1$-nullity of Sasakian manifolds. We prove that, on a connected complete Sasakian manifold, the minimum $1$-nullity index is either $1$, $3$, or the dimension of the manifold.

### 方法
We characterize local $3$-Sasakian structures via skew-symmetry of the splitting tensor and, in the complete case, identify the first Chern class of a natural complex line bundle as the obstruction to the existence of a global $3$-Sasakian structure.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Finally, we show that a single regular Sasakian metric on a sphere can realize all odd pointwise indices and that, without completeness, every odd constant rank can occur.

### 24. Fluctuations of the lattice point enumerator of Gaussian polytopes

- 作者：Javier Martín Goñi, Joscha Prochno｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27146v1

### 背景/问题
Let $K_n$ be the convex hull of $n$ independent standard Gaussian points in $\mathbb{R}^d$, and let $G_d(K_n)$ be the number of points of $\mathbb{Z}^d$ in $K_n$. For every fixed $d\geq4$, we prove a central limit theorem for $G_d(K_n)$ with Kolmogorov distance at most $C_d(\log n)^{-(d-2)/4}(\log\log n)^d$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For the matching upper bound in dimensions $d\geq5$, we estimate the inclusion probabilities on the neighbouring spheres and count pairs of lattice points at small distance from one another.

### 25. Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability

- 作者：Mauricio Gonzalez-Soto｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27143v1

### 背景/问题
In Bayesian nonparametric inference, an agent may choose a prior over causal graphs on the grounds of symmetry and full support without having considered what probabilities she wishes to assign to particular causal claims. To what extent are these probabilities already determined by such requirements?

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Finally, we give conditions under which, for any strictly positive joint distribution of the measured variables, the same finite DAG and the same observational distribution are compatible with positive, negative and zero causal risk differences for a binary treatment and outcome.

### 26. Alternative Force Splittings for Cosmological Tree-Particle-Mesh Simulations

- 作者：Timon Thomas｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27139v1

### 背景/问题
Cosmological Tree-Particle-Mesh (TreePM) simulations conventionally split the gravitational interaction into short- and long-range contributions using the complementary error function, whose numerical evaluation constitutes a substantial fraction of the cost of the short-range tree walk. I propose compact polynomial splitting functions of 5th and 8th order that vanish beyond the splitting scale, and I present the modifications of the TreePM algorithm needed to incorporate them.

### 方法
I propose compact polynomial splitting functions of 5th and 8th order that vanish beyond the splitting scale, and I present the modifications of the TreePM algorithm needed to incorporate them. To establish that they are a viable alternative to the standard approach, I analyse dark-matter-only simulations and compare halo mass functions, power spectra, and force error statistics, finding virtually identical results for all splitting schemes.

### 实验/数据
Cosmological Tree-Particle-Mesh (TreePM) simulations conventionally split the gravitational interaction into short- and long-range contributions using the complementary error function, whose numerical evaluation constitutes a substantial fraction of the cost of the short-range tree walk. To establish that they are a viable alternative to the standard approach, I analyse dark-matter-only simulations and compare halo mass functions, power spectra, and force error statistics, finding virtually identical results for all splitting schemes. The newly developed compact polynomial splitting functions reduce the runtime of these simulations by up to $\approx 25\%$.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The newly developed compact polynomial splitting functions reduce the runtime of these simulations by up to $\approx 25\%$.

### 27. The Capacity of a One-Bit MIMO Channel Almost Never Has an Exact Expression: Non-Analyticity in the Power

- 作者：Ahmad Khan｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27133v1

### 背景/问题
We study the capacity $C(H,P)$ of the MIMO channel with one-bit output quantization, $Y=\mathrm{sign}(Hx+Z)$, with channel knowledge at the transmitter, as a function of the power $P$. We call a function an exact expression if it equals $C(H,\cdot)$ on $(0,\infty)$ and is real-analytic there; every formula that composes analytic functions inside their domains of analyticity, without case distinctions, is of this kind, and so are the known closed forms.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Results proved by hand, proved with a computer, proved conditionally, and merely tested are kept strictly apart.

### 28. Sharp Steklov bounds and quantitative rigidity of convex domains

- 作者：Zhishu Wang｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27131v1

### 背景/问题
We study quantitative rigidity of the unit ball for the Steklov problem. On a smooth bounded convex domain in $\mathbb{R}^n$ with $n\ge2$ and principal curvatures at least one, the Hausdorff distance $R$ to the nearest unit ball satisfies $R\asymp_n 1-\frac{1}{σ_n}$, where $σ_n$ is the $n$th positive eigenvalue.

### 方法
The first $n-1$ positive eigenvalues may all approach one with $R$ bounded away from zero. For $\ell=2,3$, we identify the first $j$ in the cluster of degree $\ell$ for which $R\asymp_n 1-\frac{\ell}{σ_j}$ and prove sharpness by smoothing intersections of unit balls.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For $\ell=2,3$, we identify the first $j$ in the cluster of degree $\ell$ for which $R\asymp_n 1-\frac{\ell}{σ_j}$ and prove sharpness by smoothing intersections of unit balls.

### 29. Real Rational Surface Automorphisms: Mapping Class Factorizations and Artin Groups

- 作者：Kyounghee Kim｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27120v1

### 背景/问题
We consider a family of real quadratic birational maps of the projective plane that preserve a cuspidal cubic and lift to automorphisms $F$ of complex rational surfaces $X$. The family is indexed by orbit data consisting of three positive integers $n_1,n_2,n_3$ and a fixed cyclic permutation.

### 方法
未在摘要中明确给出。

### 实验/数据
The family is indexed by orbit data consisting of three positive integers $n_1,n_2,n_3$ and a fixed cyclic permutation. From the orbit data, we compute the outer automorphism of $π_1(Σ_N)\cong\mathbb{F}_N$ induced by $F^{-1}$.

### 结果
We consider a family of real quadratic birational maps of the projective plane that preserve a cuspidal cubic and lift to automorphisms $F$ of complex rational surfaces $X$. Furthermore, these factorizations give rise to explicit lifts of the corresponding mapping classes to the Artin group $A(E_N)$. We show that, under the canonical projection to the Coxeter group $W(E_N)$, these Artin lifts recover, up to conjugacy, the actions of $F^{-1}$ on the Picard lattices of the corresponding complex rational surfaces.

### 结论/启示（面向电商发券、定价、营销算法等应用）
We show that, under the canonical projection to the Coxeter group $W(E_N)$, these Artin lifts recover, up to conjugacy, the actions of $F^{-1}$ on the Picard lattices of the corresponding complex rational surfaces.

### 30. A Sharp Viscosity Threshold for Three-Dimensional Radial Compressible Flow with $H^3$ Data

- 作者：Kexin Li, Yuhang Wu｜年份：2026｜发布时间：2026-12-16｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.27118v1

### 背景/问题
The three-dimensional compressible Navier--Stokes equations are studied for large radial data in a ball with no-slip boundary conditions and in the whole space with positive far-field density. For the pressure law $P=κρ^γ$ with $κ>0$, we consider viscosities $μ=aρ^α$ and $λ=bρ^α$, $2/3\leα\le1$.

### 方法
For compatible radial $H^3$ data with initial density bounded away from zero, we identify the same sharp threshold $f(α)$ for the ratio $b/a$ on both domains.

### 实验/数据
The three-dimensional compressible Navier--Stokes equations are studied for large radial data in a ball with no-slip boundary conditions and in the whole space with positive far-field density. For compatible radial $H^3$ data with initial density bounded away from zero, we identify the same sharp threshold $f(α)$ for the ratio $b/a$ on both domains. If $b/a>f(α)$, then for every $γ\ge1$ there exist such data for which vacuum forms at the centre in finite time.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The density stays uniformly bounded above and away from zero, and the solution converges to equilibrium in $H^3$, exponentially on the ball.
