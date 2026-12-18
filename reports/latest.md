# CausalRadar 日报 - 2026-12-18

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. Curse of Corpus: Do Models Reason Beyond Counting and Composition?

- 作者：Subrata Ashe, Thomas Rochman, Naren Nallapareddy, Adhithya Ravichandran｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.29403v1

> 命中：hit_scenario=['ads']

### 背景/问题
Process reward models are often evaluated with step-level AUROC, computed per corpus or averaged over corpora. Under the absorbing-label convention, which marks the first incorrect step and every later step as incorrect, this number can reward a verifier that reads no reasoning but knows where a step sits in a solution.

### 方法
Process reward models are often evaluated with step-level AUROC, computed per corpus or averaged over corpora. We propose A[hazard], a family of first-error metrics whose headline form keeps each solution only up to its first error and compares that error only with correct steps from the same corpus, at the same position, in solutions of the same length.

### 实验/数据
Imposing absorbing labels on otherwise identical data raises the AUROC of a position-only score by as much as 0.3124.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
AUROC averaged over corpora agrees on all 19 with native labels but on as few as 11 with absorbing labels, while the headline is the same under either labeling.

### 2. Self-Induced Livelock in LLM Agent Harnesses

- 作者：Xin Xu, Yuxiang Liu, Yang Liu, Jiayu Lu｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.29384v1

> 命中：hit_scenario=['ads']

### 背景/问题
A coding agent can read the right files yet never see them together. Its harness calls the language model and runs its tools.

### 方法
Its harness calls the language model and runs its tools. This compaction can discard a file the model needs. We replaced the model with a script that reads missing files and acts as soon as they are present.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
After each of 46 changes to loop limits with at least three weeks of follow-up, users reported the targeted loop type.

### 3. To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges

- 作者：Adam Karvonen, Johannes Treutlein, Jan Betley, Jorio Cocola, Owain Evans｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.29341v1

> 命中：hit_scenario=['ads']

### 背景/问题
Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We investigate whether chain-of-thought (CoT) monitoring and white-box interpretability methods can detect hidden biases learned through RL.

### 方法
Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We study two setups: (1) rewarding the model for biased answers (e.g., for always favoring the user), and (2) adding an unbiased LLM quality judge to the reward that evaluates the model's explanation of its answer (without reading its CoT). Models trained with an LLM judge learn to perform motivated reasoning, pursuing the favored answer whenever they can construct a plausible justification for it.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Yet we find that these methods often fail to detect biases learned in simple, realistic RL setups.

### 4. The eight-derivative action of eleven-dimensional supergravity

- 作者：Nikolay Bobev, Fridrik Freyr Gautason｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.29286v1

> 命中：hit_scenario=['ads']

### 背景/问题
We present the complete bosonic local effective action of eleven-dimensional supergravity at eight derivatives. This represents the leading M-theory correction to eleven-dimensional supergravity in the Planck length expansion.

### 方法
We present the complete bosonic local effective action of eleven-dimensional supergravity at eight derivatives.

### 实验/数据
To obtain this result we use that supersymmetry of tree-level scattering amplitudes with up to eight particles fixes all couplings of the metric and the four-form field strength, up to field redefinitions and an overall normalization. These results constitute new M-theory predictions for the strong coupling dynamics of the dual field theories.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results constitute new M-theory predictions for the strong coupling dynamics of the dual field theories.

### 5. Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring

- 作者：Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, Muhammad Haris Khan, Salman Khan, Fahad Shahbaz Khan｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.29444v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped.

### 方法
Video world models require many expensive neural evaluations along their sampling trajectories. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor for predicting complete model outputs, and as feedback on the forecast it replaces. Across four world-model families and seven benchmarks, DARC is faster and more energy-efficient than prior caches on every family, reaching 2.4-3.0$\times$ end-to-end speedup with 59-70\% lower energy on the edge-class Jetson AGX Thor and up to 3.8$\times$ across five GPU platforms, with near-reference quality.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
When all caches are tuned to the same speed, DARC stays closest to the unaccelerated model on all seven benchmarks.

### 6. Shift-Invert Matrix-Product-State Branch Analysis for Superconducting Quantum Processors

- 作者：Baptiste Hoyau, Alexander McDonald, Benjamin Levitan, Alexandre Blais｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.29320v1

> 命中：hit_abstract=['CATE']

### 背景/问题
As superconducting quantum processors grow in size, modelling large (sub)systems becomes essential to device design and calibration, since residual couplings between nearby modes produce effects that models of small subsystems cannot capture. Such modelling is intrinsically challenging.

### 方法
As superconducting quantum processors grow in size, modelling large (sub)systems becomes essential to device design and calibration, since residual couplings between nearby modes produce effects that models of small subsystems cannot capture. Such modelling is intrinsically challenging. We compute all single-excitation dressed states of an array of 77 qubits and 136 couplers, with a Hilbert space of dimension $\sim10^{111}$, and identify which of them delocalize.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These examples illustrate the kind of information that SIMBA gives access to for devices beyond the reach of exact diagonalization.

### 7. ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation

- 作者：Hao Shi, Yongxin Guo, Xingyuan Bu, Shilong Li, Hao Zhou, Kai Fan, Qiangpeng Yang, Shilei Wen｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.29305v1

> 命中：hit_abstract=['CATE']

### 背景/问题
In long-horizon agentic video generation, terminal rewards provide limited supervision for individual tool calls. Direct evaluation of alternative actions requires rendering and scoring multiple videos.

### 方法
We propose ReelBranch, a reinforcement learning framework that enables local credit assignment and policy updates before the corresponding videos are complete. ReelBranch RL ranks first among nine configurations on all three metrics, improving over the base model Qwen3.8-27B by 4.64, 5.28, and 4.08 points on VBench (6D), ViMax-Bench, and VBench-Long (6D), respectively.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
ReelBranch RL ranks first among nine configurations on all three metrics, improving over the base model Qwen3.8-27B by 4.64, 5.28, and 4.08 points on VBench (6D), ViMax-Bench, and VBench-Long (6D), respectively.

### 8. A half-integer power of the fine-structure constant resolves the helium ionization-energy anomaly

- 作者：Andrzej Czarnecki, Mariusz Puchalski｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.29281v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Helium spectroscopy provides a precision test of quantum electrodynamics (QED) in the simplest atom with electron correlation. The measured ionization energy of the $2\,^3S_1$ state in $^4$He and $^3$He exceeds the theory by nine standard deviations.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Including our estimate of higher orders brings the shift to $0.45(5)$~MHz, close to the observed discrepancy of $0.477(53)$~MHz.

### 9. DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies

- 作者：Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao, Chaowei Xiao, Yan Wang, Igor Gilitschenski 等｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.29367v1

> 命中：hit_abstract=['CATE']

### 背景/问题
World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios.

### 方法
World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios. To address this, we present DangerWorld, a controllable safety-critical world model that can generate safe and unsafe driving futures conditioned on visual history, ego meta-action, and a desired safety label.

### 实验/数据
Specifically, we first adapt a pretrained world model to a limited collection of real unsafe videos and use it to generate hazardous continuations from nominal driving histories, expanding the available safety-critical training data. Comprehensive experiments demonstrate that fine-tuning on our curated safety-critical data substantially improves the safety of existing driving policies across both open-loop and closed-loop evaluation benchmarks, including a nearly 80% reduction in unsafe driving behaviors.

### 结果
Comprehensive experiments demonstrate that fine-tuning on our curated safety-critical data substantially improves the safety of existing driving policies across both open-loop and closed-loop evaluation benchmarks, including a nearly 80% reduction in unsafe driving behaviors.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our project website is available at https://zsh2000.github.io/dangerworld/.

### 10. EgoCraft: A Recipe for Turning Human Experience into Robot Skills

- 作者：Yan Huang, Linqing Zhong, Yang Zhao, Yingqiao Wang, Xinyue Zhang, Yuan Xu, Ziyu Xiong, Jing Wu 等｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.29351v1

> 命中：hit_abstract=['policy learning']

### 背景/问题
Egocentric human videos capture everyday manipulation at scale, providing diverse interactions and environmental contexts for robot policy learning. However, unlike robot teleoperation data, they lack reliable action labels and differ in visual perspective and end-effector kinematics.

### 方法
Building on this pipeline, we introduce EgoCraft, a vision-language-action (VLA) model pre-trained on over 100,000 hours of egocentric human videos. EgoCraft achieves 58.56% average success rate on RoboCasa365 and 87.08% on RoboCasa GR1 Tabletop, demonstrating the effectiveness of our approach.

### 实验/数据
However, unlike robot teleoperation data, they lack reliable action labels and differ in visual perspective and end-effector kinematics. Hence, careful design is required to harness the full potential of egocentric data. In this work, we investigate how to comprehensively incorporate egocentric data to effectively transfer human experience into robot skills.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These findings provide empirical guidance, from supervision design to training strategy, for effective use of egocentric data.

### 11. The Roasting Marshmallows Program with IGRINS on Gemini South VII: A New Avenue for Probing Na in Ultra-hot Exoplanets

- 作者：Stefan Pelletier, David Ehrenreich, Michael R. Line, Valentina Vaulato, Matteo Brogi, Krishna Kanumalla, Jorge A. Sànchez, Peter C. B. Smith｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29439v1

### 背景/问题
Characterisations of sodium (Na) in exoplanets are nearly synonymous with transit spectroscopy of the 589\,nm doublet. Meanwhile in thermal emission, the lower planet-to-star flux contrast in the optical makes the doublet challenging to probe.

### 方法
While H$_2$O and CO are well-matched by forward models, the observed Na signals are both stronger than expected and redshifted.

### 实验/数据
未在摘要中明确给出。

### 结果
This novel characterisation of Na lines forming deeper in the atmosphere where ionisation and NLTE effects are less significant opens new possibilities for learning about planetary climate, composition, and chemistry.

### 结论/启示（面向电商发券、定价、营销算法等应用）
This novel characterisation of Na lines forming deeper in the atmosphere where ionisation and NLTE effects are less significant opens new possibilities for learning about planetary climate, composition, and chemistry.

### 12. Joint Discrete Diffusion

- 作者：Andreas Bjerregaard, Ole Winther｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29437v1

### 背景/问题
Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution.

### 方法
Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalization, and sampling.

### 实验/数据
We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalization, and sampling.

### 结果
Across four frozen backbones (iLLaDA, Dream, MDLM, and Duo), a single $\sim$100k-parameter head outperforms native decoding in half the steps ($1.9\times$ throughput) and matched token entropy.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Finally, a single cross-domain shared head extends these gains to math and code, matching finetuned accuracy roughly $1.2\times$ faster --- tasks where sampling multiple tokens per step is inherently difficult.

### 13. Beyond Little Red Dots: a RUBIES Census of Broad-line AGN at $3<z<9$

- 作者：Helena Treiber, Jenny E. Greene, David J. Setton, Raphael E. Hviding, Anna de Graaff, Gabriel Brammer, Tim B. Miller, Rachel Bezanson 等｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29432v1

### 背景/问题
JWST has extended black hole demographics at $z>3$ to faint broad-line AGN, but these samples are dominated by little red dots (LRDs), whose nature remains debated. How common are more typical broad-line AGN, and how does each population evolve?

### 方法
We present 105 broad-line AGN at $z>3.1$ from RUBIES. Our inclusive LRD selection recovers nearly all sources that published LRD selections would identify, leaving a clean sample of 46 non-LRD broad-line AGN. These measurements are critical to understanding how LRDs relate to other broad-line AGN and offer a benchmark for models of early black hole growth.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These measurements are critical to understanding how LRDs relate to other broad-line AGN and offer a benchmark for models of early black hole growth.

### 14. Quantum phase-space lithography

- 作者：Wonyong Chung｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29426v1

### 背景/问题
For an electron in a strong perpendicular magnetic field, the guiding-center coordinates form a canonical pair, $[\hat X,\hat Y]=+i\lB^2$: the drift plane is a phase space whose both coordinates are laboratory coordinates, and the frozen-index guiding-center mode has no frequency of its own, so a laboratory-static electrode pattern is its complete Hamiltonian. We develop this fact into a quantitative design method, quantum phase-space lithography: a constructive transfer function mapping gate voltages to projected guiding-center Hamiltonians through the electrostatic standoff kernel and the Landau form factor.

### 方法
We develop this fact into a quantitative design method, quantum phase-space lithography: a constructive transfer function mapping gate voltages to projected guiding-center Hamiltonians through the electrostatic standoff kernel and the Landau form factor.

### 实验/数据
For an electron in a strong perpendicular magnetic field, the guiding-center coordinates form a canonical pair, $[\hat X,\hat Y]=+i\lB^2$: the drift plane is a phase space whose both coordinates are laboratory coordinates, and the frozen-index guiding-center mode has no frequency of its own, so a laboratory-static electrode pattern is its complete Hamiltonian. Jointly programmed static magnetic and electric field profiles supply input and output on one exactly solvable theory backbone. No experiment separates the interactions, disorder correlations, and dephasing, because every sample is many-electron and no material retunes its own disorder.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The coherence time at lithographic standoffs has a calculable Johnson floor, an unmeasured surface channel, and a self-hosted measurement that is the program's opening experiment.

### 15. CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social Coordination

- 作者：Yiming Huang, Wojciech Zielonka, Siwei Zhang, Alexander Richard, Michael Zollhöfer, Lingjie Liu｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29413v1

### 背景/问题
Generating multi-person motion requires modeling both individual behavior and group-level social coordination. Existing methods either compose pairwise interactions, limiting global coordination, or jointly generate full-body motion, increasing complexity with group size.

### 方法
Generating multi-person motion requires modeling both individual behavior and group-level social coordination. Our key insight is that social coordination can be modeled jointly in a compact, socially expressive motion space without jointly synthesizing every person's full-body motion. We introduce CrowdDirector, a hierarchical generative framework that separates global social coordination from local body motion.

### 实验/数据
Experiments on Embody3D demonstrate that CrowdDirector achieves state-of-the-art performance in text-to-motion generation, motion forecasting, and relational control, while scaling to larger crowds and achieving 24.4 FPS for 32-person scenes on a single NVIDIA A100.

### 结果
Experiments on Embody3D demonstrate that CrowdDirector achieves state-of-the-art performance in text-to-motion generation, motion forecasting, and relational control, while scaling to larger crowds and achieving 24.4 FPS for 32-person scenes on a single NVIDIA A100.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Experiments on Embody3D demonstrate that CrowdDirector achieves state-of-the-art performance in text-to-motion generation, motion forecasting, and relational control, while scaling to larger crowds and achieving 24.4 FPS for 32-person scenes on a single NVIDIA A100.

### 16. Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion

- 作者：Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29405v1

### 背景/问题
Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders. Pearl's front-door criterion gives sufficient, but not necessary, graphical conditions for the validity of the front-door formula.

### 方法
Recently, Wu and Robeva proposed a generalized front-door criterion that admits strictly more front-door adjustment sets. Hence, our algorithms also find minimal and minimum identifying sets and list all minimal ones.

### 实验/数据
Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders.

### 结果
Our techniques also improve the algorithms for finding a minimum d-separator or covariate adjustment set and for enumerating all minimal ones: our running time and delay time of $O(n(n+m))$ are never worse than the previously known bounds and better for sparse graphs.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our techniques also improve the algorithms for finding a minimum d-separator or covariate adjustment set and for enumerating all minimal ones: our running time and delay time of $O(n(n+m))$ are never worse than the previously known bounds and better for sparse graphs.

### 17. Simulation-based inference of the galaxy-halo connection with kNN statistics in deep photometric surveys

- 作者：Tariq Yasin, Matt J. Jarvis, Natalia Stylianou｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29401v1

### 背景/问题
Given an assumed cosmology and structure formation model, the galaxy-halo connection can be inferred from galaxy clustering. Modern analyses must increasingly incorporate beyond-two-point statistics, photometric-redshift uncertainties, complex survey masks and cosmic variance to achieve the required precision and accuracy, but these often render the likelihood intractable.

### 方法
Given an assumed cosmology and structure formation model, the galaxy-halo connection can be inferred from galaxy clustering. We therefore develop a catalogue-level simulation-based inference framework. We apply the framework to the deep COSMOS and XMM-LSS fields in four redshift bins over 0.25 < z < 1.5, fitting each field separately and then one HOD to both.

### 实验/数据
We therefore develop a catalogue-level simulation-based inference framework. A neural posterior estimator then learns the posterior of the HOD parameters from the angular two-point function, projected k-nearest-neighbour (kNN) distributions and number density, measured exactly as on the catalogue data. We apply the framework to the deep COSMOS and XMM-LSS fields in four redshift bins over 0.25 < z < 1.5, fitting each field separately and then one HOD to both.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The framework can be applied directly to the deep fields of Euclid and LSST.

### 18. CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness

- 作者：Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29399v1

### 背景/问题
Intervention-based measures assess chain-of-thought faithfulness by supplying a modified reasoning chain to a model and recording the answer change. The answer change is interpretable only where a teacher-forced replay of the model's unmodified chain reproduces its answer under free generation and the intervention changes what the chain implies.

### 方法
Intervention-based measures assess chain-of-thought faithfulness by supplying a modified reasoning chain to a model and recording the answer change. The answer change is interpretable only where a teacher-forced replay of the model's unmodified chain reproduces its answer under free generation and the intervention changes what the chain implies. Replay validity requires this replay to reproduce the model's answer.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
At the cost of one teacher-forced condition and 3 evaluator calls per checked item, a study can establish that its numbers are interpretable before using them.

### 19. Local statistical adaptation of the nonparametric maximum likelihood estimator in mixture models

- 作者：Yanjun Han, Uriel Martínez León, Jian Qian｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29396v1

### 背景/问题
We establish a local adaptation property of the nonparametric maximum likelihood estimator (NPMLE) for one-dimensional Gaussian and Poisson mixtures. Without knowledge of the target interval, the NPMLE achieves a nearly parametric rate for squared Hellinger risk on each fixed bounded interval, uniformly over all mixing distributions.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We bound this discrepancy by a new functional inequality that may be of independent interest.

### 20. Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving

- 作者：Akshat Valse, Mahdi Samani, Ali Jannesari｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29390v1

### 背景/问题
Multi-turn LLM agents resend growing contexts each turn, relying on GPU prefix caches to bypass redundant prefill. Above an engine's cache-disabled (all-miss) throughput, steady-state service requires high KV-cache hit rates.

### 方法
In an FCFS/LRU queueing model, we prove the stability threshold equals all-miss capacity regardless of hit cost: below it follow-ups hit; above it hits cease and queues grow linearly. Under processor sharing in the model, a pool-sized non-pausing cap $n^*$ eliminates collapse at all rates and stabilizes queues below a closed-form rate. Across four A100 replicas, load-aware escape routing cascaded a 400-session surge to all 4 replicas (3/3), inflating median latency $13.7\times$ and uncached prefill $7.8\times$ over per-replica caps that kept hits cluster-wide (3/3); in our $R$-replica model, pooled per-replica $n^*$ gating eliminates collapse at all rates.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Across four A100 replicas, load-aware escape routing cascaded a 400-session surge to all 4 replicas (3/3), inflating median latency $13.7\times$ and uncached prefill $7.8\times$ over per-replica caps that kept hits cluster-wide (3/3); in our $R$-replica model, pooled per-replica $n^*$ gating eliminates collapse at all rates.

### 21. LatentSurflo: Generative Model of Consistent 3D Surface Flows

- 作者：Antoine Guédon, Nicolas Dufour, Thibaut Loiseau, Angjoo Kanazawa｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29386v1

### 背景/问题
We introduce LatentSurflo, a feed-forward model that reconstructs complete and sharp 3D scenes, unseen parts included, from one or more unposed images. LatentSurflo models a distribution over surface distributions via two coupled flow-matching models.

### 方法
We introduce LatentSurflo, a feed-forward model that reconstructs complete and sharp 3D scenes, unseen parts included, from one or more unposed images. LatentSurflo models a distribution over surface distributions via two coupled flow-matching models. Across eight indoor and outdoor benchmarks from 1 to 16 views, LatentSurflo surpasses all global and scene-completion methods in accuracy and surface sharpness while substantially outperforming per-view pointmap models in completeness.

### 实验/数据
未在摘要中明确给出。

### 结果
Across eight indoor and outdoor benchmarks from 1 to 16 views, LatentSurflo surpasses all global and scene-completion methods in accuracy and surface sharpness while substantially outperforming per-view pointmap models in completeness.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Across eight indoor and outdoor benchmarks from 1 to 16 views, LatentSurflo surpasses all global and scene-completion methods in accuracy and surface sharpness while substantially outperforming per-view pointmap models in completeness.

### 22. Local natural orbital coupled-cluster theory with gradients I: Analytical formalism and implementation

- 作者：Yu Jin, Bokang Hou, Zhenling Wang, Jiace Sun, Xing Zhang, Sandeep Sharma, Garnet Kin-Lic Chan, Huanchen Zhai 等｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29382v1

### 背景/问题
We derive and implement analytical nuclear gradients for local natural orbital coupled-cluster theory with single, double, and perturbative triple excitations [LNO-CCSD(T)] based on a closed-shell Hartree-Fock reference. Starting from the coupled-perturbed equations, we develop an explicit $Z$-vector formulation accounting for the response of molecular orbitals, localized occupied orbitals, molecular MP2 amplitudes, retained fragment orbital spaces, and fragment coupled-cluster amplitudes.

### 方法
Starting from the coupled-perturbed equations, we develop an explicit $Z$-vector formulation accounting for the response of molecular orbitals, localized occupied orbitals, molecular MP2 amplitudes, retained fragment orbital spaces, and fragment coupled-cluster amplitudes.

### 实验/数据
未在摘要中明确给出。

### 结果
We examine the accuracy and smoothness of LNO-CCSD(T) potential energy surfaces and demonstrate that an MP2 correction for LNO truncation improves the accuracy of both energies and analytical nuclear gradients.

### 结论/启示（面向电商发券、定价、营销算法等应用）
These developments enable high-accuracy investigations of molecular structures, chemical reactions, and vibrational properties beyond the practical reach of canonical CCSD(T), as well as the nuclear forces needed for the efficient training of machine-learning interatomic potentials.

### 23. New highly plausible black holes with luminous companions in Gaia DR4

- 作者：Tatiana Mouzykantskii, Zofia Kaczmarek, Vasily Belokurov｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29369v1

### 背景/问题
We search the Gaia DR4 epoch astrometry for dormant black holes in binaries with luminous companions. Among the 416 257 stars brighter than $G=16$ with RUWE$>1.15$ and no Gaia DR4 orbital solution, we look for those whose astrometric orbit requires a companion too massive to be an ordinary star.

### 方法
Our method does not rely on published orbits, and so picks up systems that fell off the edges of the Gaia DR4 binary analysis.

### 实验/数据
Independent data confirm the orbits of three: Gaia radial velocities for two and, for a $δ$ Scuti host, the timing of its pulsations. We test the search thoroughly on realistic mock data: none of 117 500 noise trials passes it, and it recovers a third of injected black holes.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We therefore regard all six as high-confidence candidates, although the search is far from exhaustive.

### 24. Compactness and bi-Lipschitz stability of Alexandrov spaces

- 作者：Nina Lebedeva｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29362v1

### 背景/问题
We prove Perelman's bi-Lipschitz stability conjecture for Alexandrov spaces. Every sufficiently accurate $δ$-approximation lies within $Cδ$ of an $L$-bi-Lipschitz homeomorphism.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
This answers a question of Alestalo, Trotsenko, and Väisälä (2003).

### 25. Verifying Invariance of ReLU Neural Network Control Systems via Constrained Zonotopes

- 作者：Hang Zhang, Xiangru Xu｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29361v1

### 背景/问题
Forward invariance ensures that trajectories starting in a prescribed set remain in that set for all future time. Verifying this property for neural network control systems (NNCSs) is challenging due to the nonlinear closed-loop dynamics induced by neural network controllers.

### 方法
This paper develops an optimization-based approach for verifying forward invariance of constrained zonotopes (CZs) for discrete-time linear plants controlled by ReLU feedforward neural networks. Furthermore, we develop a lift-and-project construction of a nested hierarchy of CZ overapproximations of the convex hull of an HZ, which becomes exact at the final level. Numerical examples evaluate the conservatism and computational costs of the proposed containment conditions, illustrate the progressive tightening of the convex-hull approximations, and demonstrate forward invariance verification for an NNCS.

### 实验/数据
Verifying this property for neural network control systems (NNCSs) is challenging due to the nonlinear closed-loop dynamics induced by neural network controllers.

### 结果
Furthermore, we develop a lift-and-project construction of a nested hierarchy of CZ overapproximations of the convex hull of an HZ, which becomes exact at the final level.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Numerical examples evaluate the conservatism and computational costs of the proposed containment conditions, illustrate the progressive tightening of the convex-hull approximations, and demonstrate forward invariance verification for an NNCS.

### 26. Contractive orbit closures and the classification of totally geodesic submanifolds of Teichmuller space

- 作者：Paul Apisa, Longsong Jia｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29359v1

### 背景/问题
We construct four new primitive rank two orbit closures, classify all totally geodesic submanifolds of Teichmuller space, and classify all invariant subvarieties in principal strata of abelian and quadratic differentials of rank at least two.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We construct four new primitive rank two orbit closures, classify all totally geodesic submanifolds of Teichmuller space, and classify all invariant subvarieties in principal strata of abelian and quadratic differentials of rank at least two.

### 27. Automorphism Finding and Logical Clifford Analysis for Quantum and Classical Codes

- 作者：Stergios Koutsioumpas, Mark Webster｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29357v1

### 背景/问题
Code automorphisms have important applications in cryptography, decoding and logical operations for quantum error-correcting codes. Finding code automorphisms can be done using Leon's algorithm or by mapping to a graph automorphism problem.

### 方法
An important application of these methods is finding a generating set of low-weight detectors for a given detector error model, which we illustrate. We benchmark our methods using classical and quantum codes from codetables.de: for smaller codes where Magma gives a result, our results are fast and accurate, whilst allowing much larger codes to be analysed. We then apply our methods to bivariate bicycle, Tanner, QGPU and affine-permutation qLDPC code families.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
In particular, for affine-permutation codes on up to 9216 qubits we obtain fold-extended logical Clifford groups of order exceeding $10^{57}$.

### 28. Programmable Polynomial Graphs: NP-Completeness of Andreev's Problem and VNP-Completeness of the Full-Length Nisan-Wigderson Family

- 作者：Alexey Dolotov, Dmitrii Gorev｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29353v1

### 背景/问题
Given lists $S_x\subseteq\mathbb F_q$ for $x\in\mathbb F_q$, Andreev's problem asks whether a polynomial $f$ of bounded degree satisfies $f(x)\in S_x$ for all $x$. We resolve Johnson's 1986 question by proving NP-completeness under deterministic many-one reductions at the strict degree bound $°f<\frac{1}{2}\sqrt{q/\log_2 q}$.

### 方法
未在摘要中明确给出。

### 实验/数据
Both results hold even over prime fields. Given a Boolean circuit of size $s\ge 2$ and any finite field of order $q\ge Cs^2\log^3 s$, we construct the lists deterministically in time polynomial in $q$. This yields VNP-completeness of the full-length Nisan-Wigderson family indexed by successive primes, at the same degree bound, over every coefficient field under nonuniform $p$-projections, answering a question of Gupta and Saha.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
If each switch fixes an entire field element, the optimum rises to $Θ(s^2\log^3 s)$.

### 29. Certified mirror randomized benchmarking without assuming exponential decay

- 作者：Nicolo Colombo｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29350v1

### 背景/问题
Mirror randomized benchmarking (MRB) underlies several error metrics hardware developers report, such as layer error rates, layer fidelities, and errors per layered gate. Computing their uncertainty requires assuming the process polarization decays exponentially with the circuit depth.

### 方法
Focusing on MRB, we obtain our certified confidence intervals for the process polarization using a recent testing-by-betting statistical approach. We prove our claims theoretically and test them against traditional approaches, such as $χ^2$ and bootstrap, on simulations matched to, and runs on, Rigetti and IBM superconducting processors.

### 实验/数据
We prove our claims theoretically and test them against traditional approaches, such as $χ^2$ and bootstrap, on simulations matched to, and runs on, Rigetti and IBM superconducting processors.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Remarkably, we rejected the exponential-decay hypothesis in all our hardware runs, showing the practical need for assumption-free certification.

### 30. SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation

- 作者：Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang, Daquan Zhou｜年份：2026｜发布时间：2026-12-17｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.29342v1

### 背景/问题
While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs.

### 方法
While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-matching WAM trained from scratch on frozen compact visual features. At each step, SwiftWAM advances dense near-term and sparse far-horizon slots with a single rolling denoising step and passes only the near-term plan to a language-blind inverse dynamics model (IDM), while natively supporting feature canonicalization and full-episode memory.

### 实验/数据
On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-billion pretrained models (including $π_{0.5}$ fine-tuned on the same 3D re-rendered data).

### 结果
While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-billion pretrained models (including $π_{0.5}$ fine-tuned on the same 3D re-rendered data). Across the LIBERO family, a 0.85B SwiftWAM outperforms all standard-trained pretrained models on natural-language paraphrasing without paraphrase augmentation (80.7%), matches or surpasses the 12.4B Fast-WAM across visual perturbation, relayout, and paraphrase suites, and reaches 97.1% on LIBERO-Para with SwiftWAM-Async.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Deployed on a single RTX 4090, a 0.63B SwiftWAM-Async runs closed-loop at 15-30 Hz, smoothly completing long-horizon manipulation tasks.
