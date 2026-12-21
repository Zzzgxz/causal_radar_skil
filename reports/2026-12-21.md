# CausalRadar 日报 - 2026-12-21

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. Sensitivity Analysis for Treatment Effect Varieties with Application to Difference-in-Differences

- 作者：Philipp Bach, Victor Chernozhukov, Sven Klaassen, Jannis Kueck, Mara Mattes, Martin Spindler｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**14.24**
- 链接：https://arxiv.org/abs/2612.31299v1

> 命中：hit_method=['difference-in-differences']；hit_title=['treatment effect', 'difference-in-differences']；hit_abstract=['treatment effect']

### 背景/问题
Unobserved confounding threatens the credibility of causal results from observational studies. Sensitivity analysis quantifies the possible bias under explicit restrictions on the strength of the confounding.

### 方法
In this paper, we address two challenges that existing approaches face in complex causal settings. First, the definition and interpretation of the sensitivity parameters depend on the causal model and on the target parameter, such as the average treatment effect (ATE), the ATE on the treated (ATT) or the ATE on the untreated (ATU). We propose a stacking construction that yields bias bounds and inference for weighted averages of the effects of single cohorts and periods.

### 实验/数据
We derive Neyman-orthogonal scores for debiased machine learning, report simulation evidence and apply the method to the effect of hospitalizations on out-of-pocket medical spending.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We derive Neyman-orthogonal scores for debiased machine learning, report simulation evidence and apply the method to the effect of hospitalizations on out-of-pocket medical spending.

### 2. Design Debt in Neural Retrieval: Encoders Should Read Like BM25

- 作者：Pierre Erbacher, Thibault Formal, Paulo Roberto Moura Junior, Cosimo Rulli, Sebastian Bruch｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**4.74**
- 链接：https://arxiv.org/abs/2612.31336v1

> 命中：hit_scenario=['ads']

### 背景/问题
Neural retrievers are typically fine-tuned from general-purpose encoders, thereby inheriting design choices that were not made with retrieval in mind-what we call design debt. Whereas text generation depends on fine-grained linguistic features, we hypothesize that retrieval relies mainly on coarse-grained matching between queries and documents, so that encoders trained on raw text spend capacity modeling linguistic variation that retrieval does not need.

### 方法
Whereas text generation depends on fine-grained linguistic features, we hypothesize that retrieval relies mainly on coarse-grained matching between queries and documents, so that encoders trained on raw text spend capacity modeling linguistic variation that retrieval does not need. In a controlled setting, we apply it across the entire modeling pipeline: tokenizer training, encoder pretraining at three parameter scales (17M, 68M, and 150M), and fine-tuning as dense, late-interaction, and sparse retrievers. We then scale up this approach with modern pretraining data and retrieval training recipes, and release two encoders, Racine-xs at 17M parameters and Racine at 150M parameters, which reach state-of-the-art or very competitive results at their respective scales for all three retrieval architectures.

### 实验/数据
We then scale up this approach with modern pretraining data and retrieval training recipes, and release two encoders, Racine-xs at 17M parameters and Racine at 150M parameters, which reach state-of-the-art or very competitive results at their respective scales for all three retrieval architectures.

### 结果
Beyond the efficiency gains from shorter input sequences, normalization makes encoders more effective at retrieval, as they operate on units better suited to matching. We then scale up this approach with modern pretraining data and retrieval training recipes, and release two encoders, Racine-xs at 17M parameters and Racine at 150M parameters, which reach state-of-the-art or very competitive results at their respective scales for all three retrieval architectures.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our results suggest that what an encoder reads matters as much as how it is trained, and that foundation models for retrieval should not simply inherit the design choices of general-purpose models.

### 3. Learned wait predictions at battery swap stations: online updating helps riders while nightly retraining harms them

- 作者：Toan Thang Nguyen, Daniel Chung, Duc Tran Trung, Doanh Nguyen-Ngoc｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**4.74**
- 链接：https://arxiv.org/abs/2612.31238v1

> 命中：hit_scenario=['ads']

### 背景/问题
Swap stations for electric motorbikes publish how many charged batteries each cabinet holds, but the display reaches riders with a delay. Riders acting on the same old display can empty the cabinets it shows as full.

### 方法
We study such an app with an agent based model of riders and swap cabinets on a district road network in Hanoi over many working days. Blending each nightly fit with the previous model removes this cycle.

### 实验/数据
未在摘要中明确给出。

### 结果
A predictor shared by all riders and updated after every visit removes the cost of the delay, and a small neural network does better than current counts.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Under overload only the neural network stays stable, and app users gain most when about half the riders use it.

### 4. An exponential gap in fixed-block estimates of quantum capacity

- 作者：Yuyao Jian｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.31349v1

> 命中：hit_abstract=['CATE']

### 背景/问题
The quantum capacity of a noisy channel is the largest rate at which it can reliably transmit quantum states. Computing this rate generally requires optimizing the coherent information over blocks of channel uses.

### 方法
As the erasure probability approaches one half from below, the capacity vanishes quadratically in the distance to threshold.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Removing coherence between the sites preserves all one-site states but makes the coherent information negative.

### 5. A Multi-Compartment Pickup and Delivery Problem: Parallel and Reinforcement Learning-Guided ALNS Approach

- 作者：Mikele Gajda, Bissan Ghaddar, Olivier Gallay｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.31324v1

> 命中：hit_abstract=['CATE']

### 背景/问题
We introduce and investigate the Multi-Compartment Pickup and Delivery Problem with Time Windows and Alternative Destinations (MCPDP-TWAD). Inspired by omnichannel and multi-retail delivery systems, we consider a fleet of vehicles with compartmentalized capacity serving multiple customer orders simultaneously.

### 方法
We formulate the problem as a Mixed Integer Linear Programming (MILP) model, derive valid inequalities and optimality-preserving reductions, and develop a Branch-and-Cut algorithm for exact solutions. Finally, combining the strengths of both extensions, we propose a modular metaheuristic framework (DRL-pALNS) that integrates parallelization and reinforcement learning capabilities, performing strongly on the largest and most difficult instances while offering potential for adaptation to other combinatorial optimization problems.

### 实验/数据
未在摘要中明确给出。

### 结果
To improve computational efficiency, we explore parallelization techniques, leading to a parallel ALNS variant (pALNS). We also investigate Deep Reinforcement Learning (DRL) to improve solution quality, resulting in a DRL Hyperheuristic (DRLH) tailored to our problem.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Under equal CPU effort, DRL-pALNS reduces the mean objective relative to sALNS by 2.32% overall and by 4.11% on the largest category e, while delivering a 3.30x wall-clock speedup.

### 6. Low-Schmidt-rank approximation of bipartite pure quantum states

- 作者：Nathaniel Johnston, Chi-Kwong Li｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**4.24**
- 链接：https://arxiv.org/abs/2612.31197v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Given a positive integer r and a bipartite pure quantum state $|v\rangle$, we study the problem of approximating $|v\rangle$ as closely as possible by a pure state with Schmidt rank at most r. An optimal approximant is obtained by truncating and then renormalizing the Schmidt decomposition when r = 1 or when the norm used to measure distance is the Euclidean norm.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
On the other hand, for every positive integer N, there are local dimensions and values of r and k for which every farthest state in the Ky Fan k-norm has at least N distinct Schmidt coefficients.

### 7. Delta3R: Delta Memory for Streaming 3D Reconstruction

- 作者：Yang Liu, Zhenwei Wang, Yijia Guo, Pengfei Wang, Chenjie Cao, Junta Wu, Penghao Zhao, Jinhao Zhang 等｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31363v1

### 背景/问题
Streaming 3D reconstruction recovers camera poses and scene geometry online from video streams. Its central challenge is to preserve long- and short-range geometric evidence with bounded memory and per-frame computation, while limiting error accumulation over long sequences.

### 方法
To address this challenge, we present Delta3R, a streaming reconstruction model built around Frame-wise Delta Attention (FDA).

### 实验/数据
Streaming 3D reconstruction recovers camera poses and scene geometry online from video streams. On the extended SpatialBench Dense benchmark covering 119 scenes from 16 datasets, Direct Mode already surpasses competing streaming and optimization-based methods in AUC@30, depth accuracy, and point-cloud F-Score, improving these metrics by 2.6, 9.7, and 4.6 percentage points, respectively, over the strongest competing result for each metric.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Additional reconstruction results are presented in the supplementary videos.

### 8. Tracing Semantic Table Annotations at Scale with MammoTab 2026

- 作者：Marco Cremaschi｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31350v1

### 背景/问题
We present MammoTab 2026 (v3.0 alpha), a dataset of 1,640,075 English Wikipedia tables for semantic table interpretation. Its annotations link 43,244,466 cells to Wikidata entities, assign classes to 1,903,853 columns and specify Wikidata properties for 524,932 ordered pairs of columns.

### 方法
We present MammoTab 2026 (v3.0 alpha), a dataset of 1,640,075 English Wikipedia tables for semantic table interpretation. Earlier editions relied on Wikipedia links spanning entire cells to identify entities.

### 实验/数据
We present MammoTab 2026 (v3.0 alpha), a dataset of 1,640,075 English Wikipedia tables for semantic table interpretation. Its annotations link 43,244,466 cells to Wikidata entities, assign classes to 1,903,853 columns and specify Wikidata properties for 524,932 ordered pairs of columns. The dataset contains 1.67 times as many tables as the 2022 edition and 1.95 times as many as the 2025 edition.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Estimating accuracy across the dataset requires independent human assessment.

### 9. Modeling Unseen Data with Structural Curvature Decomposition Generates Accurate Predictions of Gene Expression in Diverse Contexts

- 作者：Jason Z. Kim, Nicolas Perrin-Gilbert, Erkan Narmanli, Alexandre Lanau, Philippe Martin, Christopher R. Myers, Itai Cohen, Joshua J. Waterfall 等｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31348v1

### 背景/问题
Natural systems with emergent behaviors often organize along low-dimensional and nonlinear manifolds of high-dimensional spaces. For example, despite the tens of thousands of genes in the human genome, the principled study of genomics is fruitful because cells rely on coordinated gene programs that result in lower dimensional phenotypes.

### 方法
To uncover this organization from data, many nonlinear dimensionality reduction techniques construct models by preserving structure in the measured high-dimensional data along low-dimensional spaces. However, the nonlinearities can produce excess distortions that lead to model parameters that are difficult to interpret, and to inaccurate predictions for new out-of-distribution (OOD) data from previously unseen conditions. SCD produces a mathematically complete decomposition of all distortions in dimensionality reduction, and selectively regularizes them to model and extrapolate the structure of not only the data, but also of the underlying physical processes that generate the data for accurate OOD prediction.

### 实验/数据
Natural systems with emergent behaviors often organize along low-dimensional and nonlinear manifolds of high-dimensional spaces. To uncover this organization from data, many nonlinear dimensionality reduction techniques construct models by preserving structure in the measured high-dimensional data along low-dimensional spaces. However, the nonlinearities can produce excess distortions that lead to model parameters that are difficult to interpret, and to inaccurate predictions for new out-of-distribution (OOD) data from previously unseen conditions.

### 结果
To demonstrate its utility, we apply SCD on single-cell RNA sequencing (scRNA-seq) and bulk RNA-seq datasets for development, cell differentiation, and cancer gene expression, and find that SCD outperforms other methods in predicting gene expression profiles in unseen conditions and time points, and more importantly it provides consistent latent embeddings that preserving both local and global structure, and recovers known single-gene and gene program drivers.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Broadly, we anticipate that applying SCD to data-driven models will enable more robust, predictive, and generalizable models in any high-dimensional system with emergent low-dimensional behavior.

### 10. AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning

- 作者：Rui Li, Zexin He, Chengkai Jin, Zhi Hou, Xingang Pan｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31345v1

### 背景/问题
While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme.

### 方法
While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We further propose reflective fine-tuning (ReF$^2$T), a reflection-guided self-training method that improves the agent by learning from its own mistake-recovery trajectories.

### 实验/数据
Trained with LIBERO assets in pure simulation with a single Franka arm, AuroRUA generalizes effectively to real-world unseen objects and tasks, using previously unseen AgileX Piper single-arm and bimanual setups.

### 结果
We further propose reflective fine-tuning (ReF$^2$T), a reflection-guided self-training method that improves the agent by learning from its own mistake-recovery trajectories. Quantitatively, AuroRUA achieves an 80.9% success rate on all four suites of LIBERO-PRO, with better generalization on ManiSkill3 than prior methods.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Additionally, AuroRUA executes 5-50$\times$ faster than prior methods with extensive reasoning.

### 11. Massive amplitude relations in type IIB superstring theory

- 作者：Carlos R. Mafra｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31340v1

### 背景/问题
We derive new relations between the tree-level and one-loop kinematic factors of four-point amplitudes involving one first-massive-level state and three massless states of type IIB superstring theory. We show that the polarization dependence of previously observed amplitude relations is a consequence of the charge content of the external states and the charge dependence of the amplitude relations.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We construct compact covariant expressions for all irreducible massive R--R polarizations and establish nonvanishing examples of the amplitude identities by explicit component calculations.

### 12. Tariff Propagation and Strategic Trade Policy in Multimarket Networks

- 作者：Alba Ochoa, Norma Olaizola｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31339v1

### 背景/问题
We study how tariffs propagate across interconnected markets when firms compete in several destinations and their production costs depend on total output. Market participation is represented as a bipartite network of firms and markets, and a tariff on a single firm--market link affects quantities across the entire network through two channels: competition within markets and cost linkages across markets.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Network structure shapes both how tariff shocks are transmitted and the incentives to set them.

### 13. One Bond Away: In Silico Training Spectra Turn De Novo Structure Elucidation Into Analog Recall

- 作者：Karol Musielinski, Fanurs Chi-En Teh, Artur Dubrawski｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31335v1

### 背景/问题
MassSpecGym evaluates de novo molecular structure elucidation with experimental training and test molecules separated by at least ten bond edits, but simulated augmentation can reintroduce close test analogs. In the original ICEBERG augmentation corpus distributed with FRIGID, 63.8% of test molecules have a training neighbor within one edit.

### 方法
Spectrum-to-fingerprint inference is therefore the principal recovery bottleneck for the studied models.

### 实验/数据
MassSpecGym evaluates de novo molecular structure elucidation with experimental training and test molecules separated by at least ten bond edits, but simulated augmentation can reintroduce close test analogs.

### 结果
In a fixed-budget comparison, expanding the screened single-simulator pool improved fingerprint prediction. On the full corpus, a discrete-flow fingerprint predictor also modestly improved mean Tanimoto over MIST, without a consistent gain in structure recovery.

### 结论/启示（面向电商发券、定价、营销算法等应用）
These findings show that structural separation must extend to simulated augmentation if benchmark accuracy is to measure generalization.

### 14. FireWatch: Dense Spatiotemporal Survival Prediction of Wildfires

- 作者：Niklas Christoph Koser, Patryk Bartkowiak, Helge Wrede, Enrico Ronchi, Wojtek Pałubicki, S{ö}ren Pirk｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31316v1

### 背景/问题
Wildfire preparedness depends on knowing where fire may arrive and how that risk accumulates over days to weeks. We formulate wildfire forecasting as a dense, discrete-time survival prediction task.

### 方法
Our model, FireWatch, uses a spatiotemporal transformer with a neural operator head and a survival loss trained on Earth observation data. Additionally, we expand the original benchmark dataset with observations from Europe and also show that our model achieves higher accuracy when adding GEFSv12 weather forecast data. FireWatch, as a single model, can provide cumulative fire-risk maps across varying forecast horizons while outperforming all FireMPC metrics.

### 实验/数据
Our model, FireWatch, uses a spatiotemporal transformer with a neural operator head and a survival loss trained on Earth observation data. Additionally, we expand the original benchmark dataset with observations from Europe and also show that our model achieves higher accuracy when adding GEFSv12 weather forecast data. Code and data will be released.

### 结果
On held-out years of the Canadian FireMPC benchmark, our architecture achieves patch-level precision-recall AUCs of 0.659 for different future time steps, which outperform the baseline (0.575). FireWatch, as a single model, can provide cumulative fire-risk maps across varying forecast horizons while outperforming all FireMPC metrics.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Code and data will be released.

### 15. An exact solution to the three-dimensional Ising model: the arithmetic construction

- 作者：Jinzheng Li, Yuqi Li, Yidi Qi, Hao-Yu Sun｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31314v1

### 背景/问题
We give an exact solution for the dimensionless pressure of the three-dimensional Ising model with ferromagnetic nearest-neighbour interactions on the simple cubic lattice. The solution is valid at all positive temperatures and for arbitrary real uniform magnetic fields, including the critical point.

### 方法
We give an exact solution for the dimensionless pressure of the three-dimensional Ising model with ferromagnetic nearest-neighbour interactions on the simple cubic lattice.

### 实验/数据
The solution is valid at all positive temperatures and for arbitrary real uniform magnetic fields, including the critical point.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We have formally verified the main theorems in Lean 4.

### 16. DispatchEvolve: Autonomous Policy Evolution for Industrial Ride-Hailing Dispatch Engines with Multi-Objective Constraints

- 作者：Zirui Yuan, Tongfei Lyu, Kai Wan, Xu Liu, Zhui Sun, Zihao Lu, Li Ma, Hao Liu｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31313v1

### 背景/问题
Ride-hailing dispatch engines must continually adapt to changing demand, supply, and driver behavior while protecting multiple coupled business objectives. Remaining gains are concentrated in specific operating scenarios, yet which scenarios and policies to modify are unknown, and locally promising edits often conflict when integrated.

### 方法
We formulate this task as constrained multiobjective dispatch engine evolution and propose DispatchEvolve. Then, Pareto-Guided Global Engine Integration models interactions among these candidates, evaluates their combinations as complete engines, and maintains a cross-round Pareto archive of globally feasible engines.

### 实验/数据
From this archive, an assessment trained on historical A/B records ranks them for the next round or online test. In four production A/B tests, DispatchEvolve yields positive CR and GMV estimates in every city, with nominally significant single-city gains up to 1.07% in CR, 1.32% in GMV, and 0.97% in AR, along with a 3.09% DCAA reduction.

### 结果
On held-out replay logs from four cities, DispatchEvolve is the only evaluated method to improve all six objectives in every city under the matched budget, with 0.350% macro-average feasible improvement versus 0.088% for the strongest baseline. Across cities, it improves all six objectives on average after 15 equivalent engine evaluations, whereas the strongest baseline improves only five after 30. In four production A/B tests, DispatchEvolve yields positive CR and GMV estimates in every city, with nominally significant single-city gains up to 1.07% in CR, 1.32% in GMV, and 0.97% in AR, along with a 3.09% DCAA reduction.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Project page: https://dispatchevolve.github.io/.

### 17. The Mori cones of the minimal models of the Schoen threefolds

- 作者：Cécile Gachet, Long Wang｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31302v1

### 背景/问题
Schoen threefolds are a class of smooth Calabi-Yau threefolds with Picard number 19. In our previous work with H.-Y.

### 方法
Stenger, we proved that each of the many minimal models of a Schoen threefold, has a rational polyhedral nef cone, except for the Schoen threefold itself. Motivated by this result, we now describe the Mori cone of each of these minimal models explicitly by listing its extremal rays with a geometric interpretation. Along the way, we classify all fibrations and all primitive birational contractions of each minimal model in terms of simple combinatorial data.

### 实验/数据
Along the way, we classify all fibrations and all primitive birational contractions of each minimal model in terms of simple combinatorial data.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We also provide an explicit description of the Mori cone as a Minkowski sum of smaller cones of geometric origin.

### 18. Local geometry of large deviations near the origin of random walks in random environment

- 作者：Alejandro F. Ramírez, Leonardo Rolla, Christophe Sabot, Weile Weng｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31284v1

### 背景/问题
We consider random walks in uniformly elliptic i.i.d. random environments on $\mathbb Z^d$, $d\ge2$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The starting point for the non-nestling proofs is the identification of a trapping mechanism which dominates the large deviations at $0$.

### 19. Bernstein Shape Maps for Smooth Soft-Robot Planning with Continuous Clearance Bounds

- 作者：Jahan Zeb Gul｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31283v1

### 背景/问题
Discrete collision checks can miss contact during a soft robot's motion. We couple a fitted tensor Bernstein shape map with smooth activation planning and an interval bound over continuous time and every segment of its predicted polygonal body.

### 方法
未在摘要中明确给出。

### 实验/数据
Median end-to-end sequential planning takes 2.00 s (p95 2.13 s), placing the method in the offline or quasi-static planning regime.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Physical safety requires additional bounds on geometry, radius and tracking error.

### 20. QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding

- 作者：Zhi-Kai Chen, Mo-Han Ding, Wen-Hao Guo, De-Chuan Zhan, Han-Jia Ye｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31275v1

### 背景/问题
Autoregressive decoding generates one token at a time, limiting the speed of language model inference. In speculative decoding, a smaller model drafts tokens, and the target model verifies them in parallel.

### 方法
Autoregressive decoding generates one token at a time, limiting the speed of language model inference. In speculative decoding, a smaller model drafts tokens, and the target model verifies them in parallel. In multi-candidate speculative decoding, the draft model independently samples a group of candidates for the next token, and accepting any one of them lets decoding continue along its draft branch.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our code is available at https://github.com/Czzzk/QuotaAccept

### 21. Acyclic and star colorings of hypercubes, grids and tori

- 作者：Alaittin Kırtı şoğlu｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31272v1

### 背景/问题
An acyclic coloring is a proper vertex coloring with no bichromatic cycle, and a star coloring is a proper vertex coloring with no bichromatic path on four vertices. Let $G$ and $H$ be bipartite graphs that each admit a $2$-distance coloring with $k$ colors, that is, a coloring in which vertices at distance at most two receive distinct colors.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For tori, we show that under suitable divisibility conditions on the cycle lengths, the acyclic and star chromatic numbers are $d+2$ and $d+3$, respectively.

### 22. Sharp Determinant Inequalities and the Schatten Trace Class

- 作者：Daniel Galicer, Mariano Merzbacher, Damián Pinasco｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31270v1

### 背景/问题
We determine the maximal volume of a convex body of real $n\times n$ matrices subject to a prescribed bound on the absolute determinant, and show that the extremizers are precisely the images of the Schatten trace norm ball under left and right multiplication by invertible matrices. We also establish a sharp determinant inequality for sums of matrices drawn from measurable sets and characterize all equality cases in the convex setting.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Chen concerning the optimal constants in three determinant inequalities.

### 23. How topological are the surface states of UTe$_2$?

- 作者：Igor de Melo Froldi, Adeline Crépieux, Emile Pangburn, Catherine Pépin, Hermann Freire, Cristina Bena｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31256v1

### 背景/问题
The heavy-fermion superconductor UTe$_2$ is a leading candidate for intrinsic spin-triplet, odd-parity superconductivity, and scanning tunneling microscopy has revealed surface states in this material. Here, we investigate the topological character of these states on the three high-symmetry surfaces and on the natural cleavage plane (011) for all odd-parity pairings allowed by crystal symmetry.

### 方法
We identify three groups of surface states and determine which topological invariant, if any, protects each.

### 实验/数据
The third group includes the states that give rise to the scattering wave vectors observed in recent quasiparticle interference experiments (QPI).

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Besides, when this symmetry is broken, as expected in the real material, these states acquire a small gap, and we, therefore, denote them as quasi-topological.

### 24. Finiteness of logarithmic Hitchin systems of fixed dimension

- 作者：Victor Alekseev｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31252v1

### 背景/问题
A Hitchin system is a symplectic leaf of the moduli space of logarithmic $G$-Higgs pairs on a pointed curve, together with its Hitchin map. We ask how many leaves of dimension $2r$ occur, up to isomorphism, over all classical groups $G$ and all nilpotent residues.

### 方法
未在摘要中明确给出。

### 实验/数据
Their residue data lie in $37$ sporadic cases and seven infinite families, and every datum of one family is realized.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Their residue data lie in $37$ sporadic cases and seven infinite families, and every datum of one family is realized.

### 25. Fundamental Scaling Laws Between Convection Zone and Coronal Currents in Solar Active Regions

- 作者：Craig D. Johnston, Peter W. Schuck, Mark G. Linton｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31251v1

### 背景/问题
Electric currents in the convection zone and corona shape the magnetic structure of the solar atmosphere, heat the plasma and power explosive phenomena such as solar flares, filament eruptions and coronal mass ejections. However, the origin of coronal currents in active regions and their relationship to convection zone currents remain poorly understood because these current systems have not previously been characterized separately.

### 方法
未在摘要中明确给出。

### 实验/数据
Here, Carl's Indirect Coronal Current Imager is applied to Solar Dynamics Observatory/Helioseismic and Magnetic Imager vector magnetograms to separately measure the magnetic fields generated by convection zone currents, radial currents through the photosphere, and coronal currents. At all 52 strong PILs, coronal currents are parallel to convection zone currents, while the magnitudes of the magnetic fields generated by convection zone and coronal currents scale linearly with each other and with those generated by radial currents through the photosphere, revealing scaling laws between these current systems.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results establish that strong magnetic shear along PILs arises naturally from the parallel alignment of convection zone and coronal currents.

### 26. A variational criterion for the mixed Christoffel-Minkowski problem

- 作者：Emil Dare, Daniel Hug, Markus Kiderlen｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31245v1

### 背景/问题
We establish a variational criterion for the mixed Christoffel--Minkowski problem of prescribing a mixed area measure of convex bodies in $\mathbb R^n$, one of which occurs $k$ times and is unknown, while the remaining bodies are fixed. Let $\mathcal C$ be a tuple of $(n-1-k)$ fixed bodies and assume that $V(B^n[k+1],\mathcal C)>0$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
When zeros are allowed, we characterize the $(k+1)$-dimensional solutions by the vanishing of projected densities.

### 27. From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration

- 作者：Wanyu Du, Sandesh Swamy, Min Bai｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31243v1

### 背景/问题
Natural language (NL) policy authoring systems translate NL policies into domain-specific languages (DSLs) for automated enforcement, providing an important safety layer for AI agents. However, NL policy statements are often ambiguous: in ''Deny large refunds'' the action to take is clear, but what counts as 'large' is left open.

### 方法
We present a two-stage disambiguation system that detects ambiguous policies and generates schema-grounded candidates to guide users toward their intended interpretation. For evaluation, we introduce an ambiguity taxonomy and a schema-grounded data generation framework that synthesizes a benchmark of 2K policies.

### 实验/数据
For evaluation, we introduce an ambiguity taxonomy and a schema-grounded data generation framework that synthesizes a benchmark of 2K policies. Empirical experiments show that best-guess translation silently mistranslates 44.3% of ambiguous statements, while direct rejection is safe but declines nearly all of them.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our system holds mistranslation to 12.1% and recovers the intended interpretation for 84.3% of ambiguous statements, giving the highest net task utility (0.74, versus 0.53 for best-guess translation and 0.56 for direct rejection).

### 28. Evolving X-ray Foreground Absorption and Synchrotron Self-Absorption in the First Two Pulses of GRB 250704B

- 作者：Suo-Ning Wang, Bin-Bin Zhang, Yi-Han Iris Yin, Run-Chao Chen, Rong-Feng Shen, Bing Zhang｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31240v1

### 背景/问题
GRB~250704B exhibited two gamma-ray pulses during its initial prompt emission, but only the second pulse had a detected soft X-ray counterpart. Extrapolating the Pulse~1 gamma-ray spectrum into soft X-rays overpredicts the observational upper limits.

### 方法
In our illustrative foreground model, the reference column decreases by a factor of 40 between $t=0.2$ and $0.8$~s, while the effective absorbing column decreases by a factor of 300, from $6.75\times10^{23}$ to $2.25\times10^{21}$~cm$^{-2}$.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our results highlight the potential of subsecond multiband spectral evolution to probe the physical processes connecting short GRBs to their soft X-ray counterparts.

### 29. From galaxy to PDF shapes: Systematics in the joint weak lensing - galaxy clustering PDF

- 作者：Lina Castiblanco, David Gebauer, Carolyn Mill, Cora Uhlemann, Oliver Friedrich｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31232v1

### 背景/问题
One-point statistics capture key non-Gaussian information from weak lensing, and their combination with galaxy clustering offers a powerful way to jointly constrain cosmology and galaxy bias. Realising this potential requires accurate modelling of systematic effects such as shape noise, mass-mapping reconstruction, intrinsic alignments and photometric redshift errors, which can otherwise bias the inferred cosmological parameters.

### 方法
Realising this potential requires accurate modelling of systematic effects such as shape noise, mass-mapping reconstruction, intrinsic alignments and photometric redshift errors, which can otherwise bias the inferred cosmological parameters. We extend the theoretical model of the joint PDF of lensing convergence and galaxy density to include these systematics, together with multiplicative shear bias, and validate it against the CosmoGridV1 simulations at the few-percent level in the bulk of the distribution for a $15\,$arcmin angular smoothing.

### 实验/数据
We extend the theoretical model of the joint PDF of lensing convergence and galaxy density to include these systematics, together with multiplicative shear bias, and validate it against the CosmoGridV1 simulations at the few-percent level in the bulk of the distribution for a $15\,$arcmin angular smoothing. These gains are much larger than with fixed systematics, paving the way toward robust cosmological inference with next-generation data.

### 结果
In Fisher and DALI forecasts for a Stage-IV-like survey, marginalising over all systematic parameters, adding the mildly non-linear joint PDF to the tomographic $3\times2$PCF tightens the constraints on $σ_8$ and $w_0$ by factors of $2.6$ and $1.9$, and increases the Figure of Merit by factors of $4.5$ for $\{Ω_{\rm m},σ_8,w_0\}$ and $11.4$ for the full set of eight cosmological and systematic parameters.

### 结论/启示（面向电商发券、定价、营销算法等应用）
These gains are much larger than with fixed systematics, paving the way toward robust cosmological inference with next-generation data.

### 30. Computability and non-realizability of radii of convergence of loop space Poincaré series

- 作者：Jian Liu, Kefeng Liu, Xiugui Liu｜年份：2026｜发布时间：2026-12-18｜来源：arxiv｜相关度分：**2.24**
- 链接：https://arxiv.org/abs/2612.31226v1

### 背景/问题
For a finite simply connected CW complex $X$, let $ρ_X$ be the radius of convergence of the rational Poincaré series of its based loop space $\Om X$. We construct computable Liouville numbers $λ_2,λ_3,\ldots$ algebraically independent over the field generated by all finite $ρ_X$.

### 方法
From a fixed finite rational model of such an $X$ we compute $ρ_X$ to error $2^{-m}$ in $2^{O_X((m+1)2^m)}$ bit operations.

### 实验/数据
We construct computable Liouville numbers $λ_2,λ_3,\ldots$ algebraically independent over the field generated by all finite $ρ_X$.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For prescribed rational Betti numbers of $X$, the minimum radius is attained precisely by rational wedges of spheres.
