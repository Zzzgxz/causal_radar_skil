# CausalRadar 日报 - 2026-12-14

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. Path-Complete Supermartingale Certificates

- 作者：Alessandro Abate, Virginie Debauche, Mirco Giacobbe, Diptarko Roy｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**8.24**
- 链接：https://arxiv.org/abs/2612.19033v1

> 命中：hit_title=['CATE']；hit_abstract=['CATE']

### 背景/问题
Supermartingale certificates provide mathematically rigorous guarantees that a stochastic process satisfies a formal specification of its intended behaviour within a desired probability bound. However, for systems with varying parameter configurations, or subject to adversarial switching between operating modes or to arbitrary exogenous inputs, existing techniques--which rely on a single common certificate across all modes--yield overly conservative probability bounds.

### 方法
We establish a new proof rule that augments the supermartingale certificate with memory of the switching sequence using a path-complete framework. We demonstrate the proposed methodology through numerical examples: our method yields tighter probability bounds while preserving guarantees under arbitrary switching, highlighting the conservatism of common certificates and the benefits of our path-complete approach.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We demonstrate the proposed methodology through numerical examples: our method yields tighter probability bounds while preserving guarantees under arbitrary switching, highlighting the conservatism of common certificates and the benefits of our path-complete approach.

### 2. Symmetry Breaking in QED$_3$ from Anti-de Sitter Space

- 作者：Lorenzo Di Pietro, Stefano C. Lanza, Pierluigi Niro｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.74**
- 链接：https://arxiv.org/abs/2612.19013v1

> 命中：hit_scenario=['ads']

### 背景/问题
We study 3d QED with an even number $N_f$ of fermions and gauge coupling $e^2$ in rigid AdS$_3$ with radius $L$. The massless theory preserves parity, the $SU(N_f)$ flavor and the $U(1)_m$ magnetic symmetries.

### 方法
Using monotonicity arguments, we propose that this is the AdS boundary condition that minimizes the free energy density, which we compute perturbatively in $e^2L$.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For $N_f=2$, we obtain indications of a continuous transition to a trivially gapped phase at a pair of parity-related critical points for the singlet fermion mass, where the $S^3$ target space becomes round, suggesting an enhancement of the $U(2)$ global symmetry to $O(4)$.

### 3. Learning Inference Clocks for Finite-Step Generative ODEs

- 作者：Zinuo You, Zijian Shi, Xin Tian, Hongbo Bo, Pengju Zhang｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.74**
- 链接：https://arxiv.org/abs/2612.18839v1

> 命中：hit_scenario=['ads']

### 背景/问题
Finite-step sampling from generative ODEs depends on where a solver evaluates the frozen vector field. We present the Generative Inference Clock Optimization (GICO), an offline method for utility-aware allocation with the generator and solver fixed.

### 方法
We present the Generative Inference Clock Optimization (GICO), an offline method for utility-aware allocation with the generator and solver fixed.

### 实验/数据
Finite-step sampling from generative ODEs depends on where a solver evaluates the frozen vector field. We present the Generative Inference Clock Optimization (GICO), an offline method for utility-aware allocation with the generator and solver fixed. Experiments cover temporal sequences, molecular 3D coordinates, and images.

### 结果
At full observation budgets on frozen SANA, GICO-global outperforms Bayesian optimization and GICO-prompt outperforms PPO-style clock policies on ImageReward and VQAScore at all tested NFEs.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Ablations isolate weighting and refinement gains beyond selection and averaging; held-out tests support context and budget transfer without refitting.

### 4. PolyCoSci: A Recurrent Agent Harness for Polymer Discovery with Molecular Dynamics

- 作者：Guoyue Xu, Renzheng Zhang, Yuhan Liu, Sobin Alosious, Mengzhao Jia, Zehong Wang, Qian Ouyang, Yanfang Ye 等｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.19022v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Polymers are widely used in thermal applications, but most amorphous polymers have low thermal conductivities in the range of 0.1 to 0.5 W/(m K). The chemical space of candidate polymers is enormous, and physical simulation predictions, e.g., molecular dynamics (MD), cost significant time and computational resources.

### 方法
Here, we present PolyCoSci, a recurrent agent harness in which a large language model (LLM) agent starts each search round from the results of earlier rounds, mimicking what a domain expert would do.

### 实验/数据
The chemical space of candidate polymers is enormous, and physical simulation predictions, e.g., molecular dynamics (MD), cost significant time and computational resources. In each round, the agent defines a candidate polymer family with a substructure query and selects a batch of polymers ranked by a graph neural network (GNN) trained on MD data.

### 结果
The chemical space of candidate polymers is enormous, and physical simulation predictions, e.g., molecular dynamics (MD), cost significant time and computational resources.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Because the harness recorded each query, batch, and rationale before MD, the record shows how the agent made these search decisions.

### 5. SSTC: Towards a Fundamental Understanding of Sample-Specific and Sample-Agnostic Triggers in Backdoor Attacks

- 作者：Jianyao Yin, Luca Arnaboldi, Pascal Berrang, Mark Ryan｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.19015v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Existing backdoor attack evaluation paradigms primarily analyze the relationship among attack success rate, poisoning rate, and perturbation intensity, while largely overlooking the sample-specificity of triggers. Neglecting this factor can render comparisons between attacks incomplete and potentially misleading, since differences in input-dependent behavior which influence the learnability of backdoor attacks remain unaccounted for.

### 方法
Based on this structural insight, we propose a dual-model evaluation framework, termed Sample-Specific Trigger Complexity (SSTC), which quantifies sample-specificity and supports ordinal comparison across attacks. The SSTC evaluation framework can measure any valid poison sample generation process, including both white-box and black-box ones. It can also exclude all known confounding factors when performing the measurement, including linear transform complexity, trigger appearance, perturbation intensity, showing the SSTC evaluation framework being both universal and accurate.

### 实验/数据
We first establish a universal representation of the poison sample generation process and theoretically demonstrate that sample-specificity arises exclusively from its nonlinear components.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We therefore advocate the adoption of SSTC in future backdoor attack studies to provide a more complete and structurally grounded evaluation.

### 6. Why $\sqrt{2}$ has no Ford circle

- 作者：Oleg N. Kirillov｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.18982v1

> 命中：hit_abstract=['CATE']

### 背景/问题
The Ford circles over the convergents 1, 3/2, 7/5, 17/12, ... of $\sqrt{2}$ form a chain of touching circles, and their contact points all lie on the semicircle $x^2+y^2=2$, $y>0$.

### 方法
未在摘要中明确给出。

### 实验/数据
If $\sqrt{2}$ were a fraction $a/b$, its Ford circle would rest at the endpoint $(\sqrt{2},0)$ of this semicircle, and a short circle inequality shows that it would contain the contact point $T_{b-1}$.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
It is aimed at sixth-form and first-year university students.

### 7. When Should a NOVA Classifier Abstain? Benchmarking Model Uncertainty Against Expert Disagreement

- 作者：Saqib Hussain Bangash, Tanzeel Abbas, Muhammad Atif Saeed｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.18949v1

> 命中：hit_abstract=['CATE']

### 背景/问题
We examined whether the uncertainty of an automated NOVA classifier corresponds to disagreement among expert raters. Nutrient and ingredient models were developed in a family-stratified analytic sample of 120,058 Open Food Facts products, using product-family-grouped training, calibration and test partitions.

### 方法
Nutrient and ingredient models were developed in a family-stratified analytic sample of 120,058 Open Food Facts products, using product-family-grouped training, calibration and test partitions. Model uncertainty was then evaluated against the expert votes reported by Braesco et al. Temperature-scaled ingredient-model uncertainty correlated with expert vote entropy (three-seed mean Spearman rho 0.8502, 95% interval [0.794, 0.886]) and distinguished the 17 disputed foods from clear foods (AUC 0.9044).

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These findings support further assessment of disagreement-aware abstention for expert-review triage, including validation in a second multi-rater protocol.

### 8. Elementary Proof of Nagata's Inequality for Plane Curves in Arbitrary Characteristic

- 作者：Ryutaroh Matsumoto｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.18883v1

> 命中：hit_abstract=['CATE']

### 背景/问题
For any field $k$ with prime field $k_0$ and any integer $r \ge 10$, at the geometric generic $r$-tuple $P_i = (X_i:Y_i:1)$ of $\mathbb{P}^2$ over $k$, every nonzero form $f \in S_d(\overline{F})$ ($d \ge 1$, $F = k(X_1,Y_1,\ldots,X_r,Y_r)$) satisfies $\sum_{i=1}^r \mathrm{mult}_{P_i}(f) < d\sqrt{r}$, covering square $r$, unequal multiplicities, and all characteristics (including $2$ and $3$); $r=10$ is sharp. Over $\overline{k}$, the bound holds at very general $k$-rational tuples for uncountable $k$ and at some $k$-rational tuple when $\mathrm{trdeg}_{k_0} k \ge 2r$, giving unattained Seshadri constant $1/\sqrt{r}$.

### 方法
Comparing recent characteristic-zero and positive-characteristic proofs, our methodological contribution centers on Propositions 2.4(ii) and 4.1: combining characteristic-free collinear division with exponent-triangle slice estimates, retaining the nodal cubic as a formal reduction, and replacing normal-cone degeneration with a transverse perturbation in truncated polynomial rings via a $\binom{d+2}{2} \times \binom{d+2}{2}$ minor (for $3 \mid d$), yielding a scheme-free proof verified in Lean 4 (Section 5).

### 实验/数据
For any field $k$ with prime field $k_0$ and any integer $r \ge 10$, at the geometric generic $r$-tuple $P_i = (X_i:Y_i:1)$ of $\mathbb{P}^2$ over $k$, every nonzero form $f \in S_d(\overline{F})$ ($d \ge 1$, $F = k(X_1,Y_1,\ldots,X_r,Y_r)$) satisfies $\sum_{i=1}^r \mathrm{mult}_{P_i}(f) < d\sqrt{r}$, covering square $r$, unequal multiplicities, and all characteristics (including $2$ and $3$); $r=10$ is sharp.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Comparing recent characteristic-zero and positive-characteristic proofs, our methodological contribution centers on Propositions 2.4(ii) and 4.1: combining characteristic-free collinear division with exponent-triangle slice estimates, retaining the nodal cubic as a formal reduction, and replacing normal-cone degeneration with a transverse perturbation in truncated polynomial rings via a $\binom{d+2}{2} \times \binom{d+2}{2}$ minor (for $3 \mid d$), yielding a scheme-free proof verified in Lean 4 (Section 5).

### 9. Hochschild Polytopes and Massey Products

- 作者：Victor Buchstaber, Mikhail Kornev｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.18847v1

> 命中：hit_abstract=['CATE']

### 背景/问题
We study infinite families of simple polytopes with one Cartesian-indecomposable generator in each positive dimension whose generated ring is closed under the facet derivation. We call them strict and prove they are nested.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The case $n=3$ recovers Baskakov's example, both a freehedron and a pellytope.

### 10. Automated Brand Impersonation Detection through Proactive Domain Discovery and AI-Assisted Classification

- 作者：Bence Korpa, Gergely Zsolt Kovács, Richard A. Dubniczky｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.18826v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Phishing sites that impersonate a brand are often overlooked by traditional phishing detection. We present a pipeline that protects a single brand, from domain discovery to analyst review.

### 方法
We present a pipeline that protects a single brand, from domain discovery to analyst review. The LLMs are easy to mislead: a single banner presenting the page as an authorized security exercise reduced the best model's detection from 97% to 4%.

### 实验/数据
To support open science, we release the dataset at: https://github.com/Brand-Impersonation-Detection

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
To support open science, we release the dataset at: https://github.com/Brand-Impersonation-Detection

### 11. Sharp Nucleus Probability Bounds: Algorithms, Hardness, and Certified LLM Sampling

- 作者：Yuha Song, Darshit Tarunkumar Shah｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.18824v1

> 命中：hit_abstract=['CATE']

### 背景/问题
How much of a nucleus sampler's output law can be certified before all output weights are known? In nucleus sampling, the same uncertain weights determine the rank order, the shortest prefix covering a fraction $ρ$ of total mass, and the normalizer on that prefix.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Noninferiority to the dense and native controls remains unestablished.

### 12. Isolated $\mathcal{N}=1$, $D=4$ Minkowski Vacua

- 作者：G. Bruno De Luca, Muthusamy Rajaguru｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19035v1

### 背景/问题
We construct isolated four-dimensional $\mathcal{N}=1$ Minkowski vacua of type IIB string theory, in which all moduli, including one from a twisted sector, are massive and no D3-branes are present. The setting is an orientifold of the $(x^3)^{\otimes 3}\otimes(x^6)^{\otimes 3}$ Landau-Ginzburg orbifold, a non-geometric background without Kähler moduli and with a large O-plane charge.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We search the space of quantized three-form fluxes with gradient-based optimization, followed by a random walk on the flux lattice, and find 2,086,650 inequivalent vacua that saturate the tadpole.

### 13. PLAMI: Efficient Robot Agents for Long-Horizon Manipulation

- 作者：Sara Pieri, Paul Pacaud, Josef Sivic, Shizhe Chen, Cordelia Schmid｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19034v1

### 背景/问题
Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead.

### 方法
Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. Combining these approaches requires an effective interface for coordinating execution, feedback, and recovery. We introduce PLAMI, an agentic framework that PLAns, Monitors, and Intervenes with a frozen VLA policy.

### 实验/数据
未在摘要中明确给出。

### 结果
Our approach achieves state-of-the-art performance, with particularly strong gains on long-horizon tasks. On RoboCasa365, PLAMI improves task success by 16.7 points while reducing inference cost by a factor of 3.6 compared with an agent using basic observation and control tools.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Extensive ablations demonstrate the benefits of execution feedback for monitoring and selective intervention.

### 14. Optimal bounds on permutation-invariant quantum error-correcting codes

- 作者：Thomas van Meer, Vladyslav Visnevskyi, Liam J. Bond, Jiří Minář, Maris Ozols, Arghavan Safavi-Naini｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19024v1

### 背景/问题
We prove an optimal scaling law for the minimum blocklength of permutation-invariant (PI) quantum codes. For PI codes which encode a logical system of dimension $K$ into qudits of local dimension $q$ and correct $t$ deletions, we derive a lower bound on the blocklength in terms of all three parameters and prove the existence of PI codes whose blocklength is within a constant factor of this bound.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Through the correspondence with fixed-excitation bosonic codes, our result determines, up to constant factors, the minimum total excitation number required to encode a logical system of dimension $K$ in $q$ bosonic modes and correct $t$ losses.

### 15. Total mean curvature and rigidity for complete spin initial data sets

- 作者：Tsz-Kiu Aaron Chow｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19023v1

### 背景/问题
Motivated by a conjecture of Gromov, we prove a sharp upper bound for the total mean curvature of a complete Riemannian spin filling of dimension $n\geq3$ with compact connected boundary $Σ$. The bound depends on a lower bound for the scalar curvature, the minimum of $H_Σ$, and the intrinsic Dirac operator of $Σ$.

### 方法
未在摘要中明确给出。

### 实验/数据
For complete spin initial data sets $(M,g,k)$ satisfying the dominant energy condition and $H_Σ\geq|\text{tr}_Σ k|$, we obtain a sharp upper bound for the total spacetime mean curvature.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
To prove the boundary Dirac inequality, we solve a chiral boundary value problem for a modified Dirac operator on regularized Jang graphs over a compact exhaustion of $M$.

### 16. FaceDiP: Identity-Level Differential Privacy for Massive Scale Open-Set Face Recognition

- 作者：Ünsal Öztürk, Hatef Otroshi Shahreza, Sébastien Marcel｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19012v1

### 背景/问题
Face recognition (FR) models are trained on millions of images, which creates potential privacy risks for the people in the training data. Differential privacy (DP) limits how much any single entry of the training data can change the trained model, up to a privacy budget $(\varepsilon, δ)$.

### 方法
Face recognition (FR) models are trained on millions of images, which creates potential privacy risks for the people in the training data. Differential privacy (DP) limits how much any single entry of the training data can change the trained model, up to a privacy budget $(\varepsilon, δ)$. We propose FaceDiP, which pretrains an FR backbone on synthetic identities and then fine-tunes this backbone under DP on real identities by forming groups of identities with a public hash and clipping the gradients per group, with a person and all of their images as the unit of privacy accounting.

### 实验/数据
Face recognition (FR) models are trained on millions of images, which creates potential privacy risks for the people in the training data. Differential privacy (DP) limits how much any single entry of the training data can change the trained model, up to a privacy budget $(\varepsilon, δ)$. We pretrain FaceDiP on eight synthetic datasets and fine-tune on WebFace42M, to our knowledge the largest FR training under an identity-level DP guarantee.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We will release source code.

### 17. Retract rationality, $R$-equivalence and weak approximation in semisimple simply connected groups

- 作者：Anand Sawant｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19010v1

### 背景/问题
We show the equivalence of retract rationality and universal $R$-triviality for all semisimple, simply connected groups over a field by proving a lifting theorem for $R$-trivial elements in the group. As a consequence, we obtain weak approximation for the subgroup of $R$-trivial elements in all semisimple, simply connected, absolutely almost simple groups.

### 方法
The main novelty of our methods is the use of certain geometric constructions arising from the relationship between $R$-equivalence classes and $\mathbb A^1$-connected components of anisotropic groups, which allow us to give uniform proofs in both isotropic and anisotropic cases.

### 实验/数据
We show the equivalence of retract rationality and universal $R$-triviality for all semisimple, simply connected groups over a field by proving a lifting theorem for $R$-trivial elements in the group.

### 结果
We show the equivalence of retract rationality and universal $R$-triviality for all semisimple, simply connected groups over a field by proving a lifting theorem for $R$-trivial elements in the group.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The main novelty of our methods is the use of certain geometric constructions arising from the relationship between $R$-equivalence classes and $\mathbb A^1$-connected components of anisotropic groups, which allow us to give uniform proofs in both isotropic and anisotropic cases.

### 18. All-order motivic solutions to the Fishnet Quantum Spectral Curve via Knizhnik--Zamolodchikov equations and the single-valuedness of the spectrum

- 作者：Mehregan Doroudiani, Ömer Gürdoğan, Julius Julius｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19008v1

### 背景/问题
We construct all-order analytic solutions to the Quantum Spectral Curve for the Fishnet Model using Knizhnik--Zamolodchikov (KZ) equations. This reduces the perturbative problem to matrix multiplication.

### 方法
We construct all-order analytic solutions to the Quantum Spectral Curve for the Fishnet Model using Knizhnik--Zamolodchikov (KZ) equations.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The properties of the observables under the Galois symmetries of motivic periods directly follow from the KZ form of the Baxter equation.

### 19. Accelerating elastoplastic property characterization under manufacturing-induced variability through stochastic inverse modeling of indentation data

- 作者：Ridwan Olabiyi, Jordan Weaver, Patxi Fernandez-Zelaia, Ashif Iquebal｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19006v1

### 背景/问题
Characterizing mechanical properties and their variability across manufacturing and processing conditions is critical for robust design and qualification, yet conventional tensile testing is destructive, material-intensive, and too slow to scale to the many specimens that manufacturing-induced variability demands. We propose a stochastic data-consistent inverse (SDCI) approach that accelerates this characterization by recovering distributions of elastoplastic properties (Young's modulus, yield strength, and strain hardening exponent) from instrumented indentation data.

### 方法
We propose a stochastic data-consistent inverse (SDCI) approach that accelerates this characterization by recovering distributions of elastoplastic properties (Young's modulus, yield strength, and strain hardening exponent) from instrumented indentation data. The approach treats local properties as random variables and accounts for measurement noise, so within-condition and between-condition variability are recovered, not just averages.

### 实验/数据
We propose a stochastic data-consistent inverse (SDCI) approach that accelerates this characterization by recovering distributions of elastoplastic properties (Young's modulus, yield strength, and strain hardening exponent) from instrumented indentation data. We validate it on synthetic data with known reference distributions and on Al-6061 under five aging conditions, and benchmark it against six alternative inverse methods. In the experiments, recovered mean properties deviate from tensile results by 3.1%, 2.3%, and 1.7% for Young's modulus, yield strength, and hardening exponent, and the recovered distributions capture the aging-induced loss of yield strength and of its site-to-site spread.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Because indentation is minimally destructive and the inversion is computationally efficient, SDCI makes high-throughput characterization of variable materials practical.

### 20. Summing up superstring scattering

- 作者：Lorenz Eberhardt, Sebastian Mizera｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19003v1

### 背景/问题
String theory's perturbative S-matrix is defined as a sum over worldsheet geometries, yet explicit scattering amplitudes beyond tree level at finite energies had remained out of reach until recently. We build on recent methods that convert moduli-space integrals into convergent sums, making the resonance structure of string amplitudes manifest and avoiding the exponential cancellations that plague direct numerical evaluation.

### 方法
As a benchmark of our understanding of string perturbation theory, we present the four-graviton amplitude in type II superstring theory with its resonance poles resummed, connecting the low-energy effective field theory regime to high energies.

### 实验/数据
As a benchmark of our understanding of string perturbation theory, we present the four-graviton amplitude in type II superstring theory with its resonance poles resummed, connecting the low-energy effective field theory regime to high energies.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
In the high-energy fixed-angle regime, we classify all the dominant complex saddle points which produce increasingly erratic oscillations.

### 21. Monocular-Inertial Multi-Gate State Estimation for Real-Time Autonomous Drone Racing

- 作者：Rodrigo Da-Silva-Gomez, Javier Melero-Deza, Rafael Perez-Segui, Miguel Fernandez-Cortizas, Martín Molina, Pascual Campoy｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.19001v1

### 背景/问题
Autonomous drone racing requires traversing a known sequence of gates at high speed while localizing onboard without GPS, where small errors rapidly lead to failure. Visual-inertial odometry (VIO), the standard solution, accumulates drift and degrades under motion blur in aggressive flight.

### 方法
We present a gate-only real-time system using just a monocular rolling-shutter camera and an inertial measurement unit, with three contributions. Second, we propose a multi-gate global Perspective-n-Point formulation that fuses the corners of all visible gates into a single, well-conditioned pose. Third, we develop a dual-state Kalman filter that compensates for perception latency and shields the flight controller from the abrupt corrections of sparse updates.

### 实验/数据
On a public high-speed racing dataset, the system achieves decimetre-level accuracy, comparable to the strongest prior monocular approach but without a VIO front-end, whereas inertial and visual-inertial baselines drift by metres.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Deployed onboard at the Abu Dhabi Autonomous Racing League (A2RL), the system ran in real time and completed full multi-lap races from qualifying to the finals.

### 22. Topology Governs Steerability: Geometry and Causal Control of Physical Variables in V-JEPA 2

- 作者：Vishal Das, Vivek Khetan｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.18975v1

### 背景/问题
Video world models learn rich motion representations, yet linear decodability does not guarantee causal control. We study a frozen V-JEPA 2 encoder on a simplified synthetic testbed (16-frame single-disk videos) to isolate how representation geometry governs steering across direction, speed, and acceleration.

### 方法
Video world models learn rich motion representations, yet linear decodability does not guarantee causal control. While margins may shift in complex natural video, satisfying a linear probe is not the same as steering a world model.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
While margins may shift in complex natural video, satisfying a linear probe is not the same as steering a world model.

### 23. Deep learning approach to the ground- and excited-state energies of particles in arbitrary one-dimensional confinement

- 作者：Adrian Radu｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.18970v1

### 背景/问题
Feed-forward neural networks with two hidden layers are used to predict the energies of the three lowest bound states of a particle in arbitrary one-dimensional confinement, with a separate network for each level. The networks take the discretized potential (1,501 points) directly as input and are trained on finite-difference solutions for 87,500 potentials that combine smooth Fourier-type profiles and piecewise-constant multi-step profiles.

### 方法
未在摘要中明确给出。

### 实验/数据
The second level has the largest errors on all data sets, while the third, learned most accurately relative to its spread, is the most sensitive to the change of generator: its normalized root mean square error (NRMSE) grows by a factor of 4.4-5.8, against 2.3-3.1 for the ground state, and it is also systematically overestimated. On 14 analytically defined wells the errors remain within the spread of the test errors, except where the energies lie below the range covered by the training data.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
On 14 analytically defined wells the errors remain within the spread of the test errors, except where the energies lie below the range covered by the training data.

### 24. Forgetting in Continual Kernel Ridge Regression with a Fixed Coreset

- 作者：Sean Hung, Adrian Candocia, Mark Davenport｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.18964v1

### 背景/问题
In continual learning, a model is trained on a sequence of tasks with the goal of adapting to new tasks while retaining performance on previous ones. When performance on a previous task deteriorates after training on subsequent tasks, this is called catastrophic forgetting --- one of the central challenges in continual learning.

### 方法
In continual learning, a model is trained on a sequence of tasks with the goal of adapting to new tasks while retaining performance on previous ones.

### 实验/数据
We extend this picture to kernel ridge regression, where a naïve continual learner must retain every data point it encounters. We show that each step of the kernel learner is a damped projection and that, when tasks are revisited cyclically, the learner converges geometrically to the minimum-norm interpolant of all the data, so that its forgetting vanishes. We then study a coreset learner that represents its function on $m$ data points.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We show that a coreset built one task at a time keeps this cycle within a neighborhood of the minimum-norm interpolant.

### 25. Stein-Bregman Transport: A Unified Theory of Diffusion, Inductive Moment Matching and Drifting

- 作者：Rui Wang｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.18959v1

### 背景/问题
Diffusion models, inductive moment matching (IMM), and drifting models train generators that take many steps, a few steps, or one step. We formulate a Stein-Bregman transport family with three coordinates: the inductive horizon $γ$, the density-power exponent $α\in[0,1]$ spanning maximum mean discrepancy ($α=0$) to smoothed Kullback-Leibler divergence ($α=1$), and the field evaluation law.

### 方法
Diffusion models, inductive moment matching (IMM), and drifting models train generators that take many steps, a few steps, or one step.

### 实验/数据
We formulate a Stein-Bregman transport family with three coordinates: the inductive horizon $γ$, the density-power exponent $α\in[0,1]$ spanning maximum mean discrepancy ($α=0$) to smoothed Kullback-Leibler divergence ($α=1$), and the field evaluation law. Forward and reverse Stein identities show that raw-sample evaluation folds an order-$k^\ast$ hidden mismatch into a degree-at-most-one field of size $σ^{-2\lfloor k^\ast/2\rfloor}$, whereas noise injection yields exact Wasserstein gradient flows for every $α$.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
On CIFAR-10, the calibrated feature-space update reaches one-step FID 18.3 at $α=1$, compared with 28.9 for legacy drifting in a separate campaign; a matched control shows a precision-recall trade-off when the exponent is lowered to $α=0.5$.

### 26. Symmetric Lagrangian products and the Viterbo conjecture

- 作者：Xiudi Tang, Chenyu Zhang｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.18952v1

### 背景/问题
Let $K$ and $T$ be origin-symmetric convex bodies lying in conjugate Lagrangian subspaces. Combining the Gromov width theorem for polar products with the known cylindrical capacity bound, we show that all normalized symplectic capacities agree on $K \times T$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We then give some examples illustrating the relations among origin-symmetry, product structure in a fixed Lagrangian splitting, and agreement of capacities.

### 27. Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model

- 作者：Shengming Yin, Zhening Liu, Ningyuan Tang, Zekai Zhang, Yanran Zhang, Chenyang Zhu, Kun Yan, Xiao Xu 等｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.18943v1

### 背景/问题
Existing open image generation models excel in specific verticals such as text rendering, portraits, and aesthetics. Although proprietary models demonstrate preliminary general-purpose generation capability, their pipelines are opaque, often agentic, and computationally heavy.

### 方法
Existing open image generation models excel in specific verticals such as text rendering, portraits, and aesthetics. Although proprietary models demonstrate preliminary general-purpose generation capability, their pipelines are opaque, often agentic, and computationally heavy. This leaves the open-source community in need of a general, fast, and strong foundation model.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The resulting model delivers strong performance, ranking first among open-source models on both text-to-image and single-image editing in LMArena.

### 28. Inf-sup Stability of Extended Cut Taylor-Hood Elements

- 作者：Erik Burman, Anita Hansbo, Peter Hansbo, Mats G. Larson｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.18939v1

### 背景/问题
We analyse Taylor-Hood elements Pk+1-Pk for the Stokes equations on unfitted meshes, with the Dirichlet condition imposed by Nitsche's method. To obtain robustness for cut elements without adding stabilization to the forms, the degrees of freedom of cut elements with only a small part in the domain are constrained by extension from nearby elements.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Numerical examples are provided.

### 29. Self-adjoint extensions of Maxwell operators on spaces with conical singularities

- 作者：Davide Tramontana｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.18927v1

### 背景/问题
We study self-adjoint extensions of Maxwell operators on metric cones in dimensions two and three to determine when a boundary condition at the vertex is needed for the associated Cauchy problem to be well posed. In dimension two, no such condition is required, regardless of the cone angle.

### 方法
未在摘要中明确给出。

### 实验/数据
Otherwise, we characterize all self-adjoint extensions by explicit conditions relating the incoming and outgoing harmonic components of the electromagnetic field at the vertex.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Each such condition yields a well-posed Cauchy problem and ensures conservation of energy.

### 30. Filament-Level Fusion of Whole-Disk U-Nets with a Learned Candidate-Quality Head

- 作者：Elian Alfonso Lopez Preciado｜年份：2026｜发布时间：2026-12-11｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.18911v1

### 背景/问题
This report describes our solution to the Solar Filament Segmentation Challenge 2026, a Kaggle competition on automatic segmentation of solar filaments in GONG H-alpha observations. Our system predicts every test image with twenty whole-disk ConvNeXt-T U-Nets (four model families x five cross-validation folds, eight-way test-time augmentation), turns every probability map into filament candidates, scores each candidate with a small CNN that predicts its matched IoU, and fuses the candidates of all members at the filament level rather than averaging maps.

### 方法
Our system predicts every test image with twenty whole-disk ConvNeXt-T U-Nets (four model families x five cross-validation folds, eight-way test-time augmentation), turns every probability map into filament candidates, scores each candidate with a small CNN that predicts its matched IoU, and fuses the candidates of all members at the filament level rather than averaging maps.

### 实验/数据
We also report a metric audit, a leave-one-family-out ablation showing that every family contributes, and ten controlled experiments that did not improve PQ, including Mask R-CNN members, a larger encoder, topology-aware losses, graph reconnection, a physical contrast prior and image-adaptive thresholds.

### 结果
We also report a metric audit, a leave-one-family-out ablation showing that every family contributes, and ten controlled experiments that did not improve PQ, including Mask R-CNN members, a larger encoder, topology-aware losses, graph reconnection, a physical contrast prior and image-adaptive thresholds.

### 结论/启示（面向电商发券、定价、营销算法等应用）
We also report a metric audit, a leave-one-family-out ablation showing that every family contributes, and ten controlled experiments that did not improve PQ, including Mask R-CNN members, a larger encoder, topology-aware losses, graph reconnection, a physical contrast prior and image-adaptive thresholds.
