# CausalRadar 日报 - 2026-12-04

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. Targeted/Double Machine Learning for Bounds on the Conditional Probability of Benefit

- 作者：Jiacheng Ge, Iván Díaz｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**10.37**
- 链接：https://arxiv.org/abs/2612.04306v1

> 命中：hit_method=['double machine learning']；hit_title=['double machine learning']；hit_abstract=['treatment effect']

### 背景/问题
Personalized decision making requires knowing more than whether individuals within particular covariate strata benefit on average. Other features of the individual treatment effect distribution can also be informative, for instance the proportions of individuals who benefit and who are harmed within covariate strata.

### 方法
We leverage recent developments in targeted/double machine learning to propose two cross-fitted estimators for these bounds: a plug-in estimator where the identified components are first estimated and then plugged into the maxima and minima, and a direct estimator that targets smooth approximations to the maxima and minima.

### 实验/数据
We study their finite-sample behavior in a simulation with latent confounding in the observational arm. In the primary simulation, plug-in estimation attains a smaller integrated mean-squared error at every sample size.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We illustrate the use of the estimators in an application to the Women's Health Initiative (WHI) study, where the plug-in estimator produces narrower estimated probability-of-benefit intervals on average than those from the smoothed and trial-only estimators for a harmonized five-year global-index outcome.

### 2. Grounded Policy Learning for Computer Use Agents

- 作者：Hyunseo Yang, Byungwoo Jeon, Jinheon Baek, Jinwoo Shin｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**8.37**
- 链接：https://arxiv.org/abs/2612.04357v1

> 命中：hit_title=['policy learning']；hit_abstract=['policy learning']

### 背景/问题
Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given screen.

### 方法
Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. To address this, we introduce Grounded Policy Learning (GPL), a simple, yet effective reinforcement learning framework that rewards a CUA for actions that match the current screen rather than for actions that are merely plausible for the given task.

### 实验/数据
未在摘要中明确给出。

### 结果
With only 1K AgentNet demonstrations, GPL improves the OSWorld-Verified success rate from 37.6% to 48.0% on Qwen3.5-9B and from 63.6% to 68.3% on UI-Venus-2-9B, while increasing screen sensitivity index from 54.7 to 63.0 on Qwen3.5-9B.

### 结论/启示（面向电商发券、定价、营销算法等应用）
With only 1K AgentNet demonstrations, GPL improves the OSWorld-Verified success rate from 37.6% to 48.0% on Qwen3.5-9B and from 63.6% to 68.3% on UI-Venus-2-9B, while increasing screen sensitivity index from 54.7 to 63.0 on Qwen3.5-9B.

### 3. Lightning Context Parallel

- 作者：Aryan V S, Guande He, Tianpei Gu, Nan Liu, Chris Rockwell, Yanke Song, Xun Huang｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**6.87**
- 链接：https://arxiv.org/abs/2612.04363v1

> 命中：hit_scenario=['ads']；hit_abstract=['CATE']

### 背景/问题
Context parallelism (CP) scales attention to long sequences by sharding the sequence across GPUs and exchanging queries, keys, values, or partial outputs between them. Existing implementations keep the attention kernel unchanged and exchange data through separate collectives and layout copies, which leaves the kernel waiting on transfers or competing with collectives for streaming multiprocessors when overlapped on another stream.

### 方法
We present Lightning Context Parallel (LCP), which fuses this communication into a single FlashAttention-4 kernel supporting Ulysses, K/V all-gather, pass-Q, and unified CP algorithms.

### 实验/数据
Existing implementations keep the attention kernel unchanged and exchange data through separate collectives and layout copies, which leaves the kernel waiting on transfers or competing with collectives for streaming multiprocessors when overlapped on another stream.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Project Page: https://a-r-r-o-w.github.io/lightning-context-parallel/

### 4. Entanglement-enhanced multimode boson bunching

- 作者：Léo Pioge, Nicolas J. Cerf, Leonardo Novo｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.87**
- 链接：https://arxiv.org/abs/2612.04308v1

> 命中：hit_scenario=['ads']

### 背景/问题
Boson bunching is a paradigmatic signature of quantum interference and is typically maximal when photons are indistinguishable in all internal degrees of freedom. This is exemplified by the seminal Hong-Ou-Mandel experiment, in which two identical photons always exit a balanced beam splitter in the same mode.

### 方法
We identify the mechanism responsible for this enhancement, in particular the fact that entanglement in the input state leads to modified suppression laws in the Fourier interferometer.

### 实验/数据
This is exemplified by the seminal Hong-Ou-Mandel experiment, in which two identical photons always exit a balanced beam splitter in the same mode. Accordingly, in multiphoton experiments, the probability that all photons exit an interferometer within a given subset of modes has been viewed as a potential experimental witness of indistinguishability, which may be suited for validating large-scale quantum interferometry experiments.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We identify the mechanism responsible for this enhancement, in particular the fact that entanglement in the input state leads to modified suppression laws in the Fourier interferometer.

### 5. Cubic Love numbers of Schwarzschild black holes: symmetry and general multipoles

- 作者：Julio Parra-Martinez, Alessandro Podo｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.87**
- 链接：https://arxiv.org/abs/2612.04246v1

> 命中：hit_scenario=['ads']

### 背景/问题
Schwarzschild black holes have zero static Love numbers at linear and quadratic order and a spurionic symmetry of the time-independent sector of General Relativity explains their naturalness and the absence of running. If in addition the response is analytic in the mass around $M=0$, the same argument implies their vanishing.

### 方法
未在摘要中明确给出。

### 实验/数据
This confirms the 15PN result and extends it to general cubic Love numbers in the electric sector, including the three leading operators coupling two $\ell=2$ and two $\ell=3$ fields, which enter at 13PN.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
All cubic Love numbers not forced to vanish by axisymmetry are nonzero and of natural size.

### 6. The Exact M5-brane Superconformal Index

- 作者：Mathew Bullimore, Rishi Mouland｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.87**
- 链接：https://arxiv.org/abs/2612.04211v1

> 命中：hit_scenario=['ads']

### 背景/问题
The superconformal index of the six-dimensional $(2,0)$ theory on $N$ M5-branes has been evaluated only in special limits, or to low orders. We propose an exact formula for it, for every $N$ and generic fugacities: a single explicit sum over $N$ nested Young diagrams, with no integral left to do.

### 方法
We propose an exact formula for it, for every $N$ and generic fugacities: a single explicit sum over $N$ nested Young diagrams, with no integral left to do.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Details are given in three companion papers.

### 7. Grab, Drop, Glue: Formalizing Deep Learning's Data Flows

- 作者：Vincent Abbott, Gioele Zardini｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.04311v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Deep learning models implement a mathematical function. Simple enough -- but these functions behave in a manner not found in other fields of mathematics, complicating a mathematical analysis.

### 方法
Deep learning models implement a mathematical function. Indeed, models exhibit additional atypical data transfer dynamics, reusing values and even employing LIFO tapes as in UNets. In this work, we introduce the heterogeneous taped category to capture these dynamics formally, bringing us closer to developing a mathematically tractable form of deep learning models.

### 实验/数据
Simple enough -- but these functions behave in a manner not found in other fields of mathematics, complicating a mathematical analysis. Indeed, models exhibit additional atypical data transfer dynamics, reusing values and even employing LIFO tapes as in UNets.

### 结果
Functions are broadcast over additional axes, load parameters, save values for backpropagation, and in some cases have random aspects and are hence better described as Markov processes.

### 结论/启示（面向电商发券、定价、营销算法等应用）
In this work, we introduce the heterogeneous taped category to capture these dynamics formally, bringing us closer to developing a mathematically tractable form of deep learning models.

### 8. Evidence of cluster-dynamical effects in the formation of Gaia DR4 black holes

- 作者：Daniel Marín Pina, Stefano Rinaldi, Michela Mapelli, Christian Burt, Víctor López Oller｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.04307v1

> 命中：hit_abstract=['CATE']

### 背景/问题
The Gaia Data Release 4 (DR4) contains 26 candidate dormant black holes (BHs) in detached binaries with luminous companions, the first sample large enough for population studies. Their formation channel, isolated binaries or star clusters, remains a key open question.

### 方法
Here, we present a Bayesian inference study comparing their orbital periods, eccentricities, and mass ratios with two synthetic populations of detectable dormant BHs: one formed in low-mass young star clusters, simulated with the $N$-body code PeTar coupled with SEVN, and one formed through isolated binary evolution, simulated with SEVN under the same assumptions. With this approach, we aim to quantify how many dormant BHs formed dynamically in clusters. The combined model is strongly preferred over purely isolated ($\ln\mathcal{B}=5.1$) and purely dynamical ($\ln\mathcal{B}=8.4$) models.

### 实验/数据
The Gaia Data Release 4 (DR4) contains 26 candidate dormant black holes (BHs) in detached binaries with luminous companions, the first sample large enough for population studies. Our simulations indicate that $71_{-16}^{+11}\%$ of all dormant BHs form in clusters, but, as they are harder to detect, they make up only $43_{-16}^{+16}\%$ of the detected sample. If $\sim16\%$ of stars form in low-mass bound clusters, clusters are $\sim4$ times more efficient per unit stellar mass than the field at forming detectable Gaia BHs.

### 结果
Our simulations indicate that, under state-of-the-art assumptions for natal kicks and binary evolution, both isolated binary evolution and cluster dynamics play a role in the evolution of dormant BHs.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our simulations indicate that, under state-of-the-art assumptions for natal kicks and binary evolution, both isolated binary evolution and cluster dynamics play a role in the evolution of dormant BHs.

### 9. Singleton Higson Coronas and Coarse Ends of Polish Groups

- 作者：Hussain Al-Rasheed｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.04289v1

> 命中：hit_abstract=['CATE']

### 背景/问题
We prove that a Polish group has a singleton full Higson corona for its intrinsic left coarse structure if and only if it is not locally coarsely bounded. The corona uses all bounded slowly oscillating functions modulo functions vanishing at infinity relative to the coarsely bounded sets, without continuity or measurability assumptions.

### 方法
For Polish groups generated by a coarsely bounded set and containing an open coarsely bounded commensurated subgroup, a locally finite coset model transfers the Stallings--Abels splitting criterion and the classical end-space classification.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Semidirect-product examples illustrate the role of a non-normal commensurated subgroup.

### 10. Primes between consecutive real powers under the Riemann hypothesis

- 作者：Balakrishnan Varadarajan｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.04283v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Assume the Riemann hypothesis. We prove that, for every real $x \ge 1$ and every $α\ge 2.2158$, the interval $[x^α,(x+1)^α]$ contains a prime.

### 方法
We also give a simpler one-term proof for $α\ge 2.218$, quantify a limitation of the present explicit-formula-Brun-Titchmarsh framework, and show, again under RH, that the exponent $11/5$ for all real $x \ge 1$ would follow from an Oppermann verification through $2.6 \cdot 10^{15}$.

### 实验/数据
未在摘要中明确给出。

### 结果
To our knowledge, this improves the best previously established exponent for all real $x \ge 1$, namely $2.25$, due to Chamberland and Straub, and their indicated refinement $2.2253$.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Finally, we describe an independently checkable prime-chain certificate for the corresponding direct computation.

### 11. Markov equivalence class sizes of affine preferential attachment graphs

- 作者：Rafael Engel, Dominik Schmid｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.04250v1

> 命中：hit_abstract=['causal inference']

### 背景/问题
In causal inference, directed acyclic graphs are generally only identified up to Markov equivalence. We study Markov equivalence class sizes for a family of random graphs generated by an affine preferential attachment mechanism.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For preferential attachment, we establish a phase transition in the asymptotic order of the expected Markov equivalence class size.

### 12. Mass thresholds and near-circular stability windows for elliptic Maxwell rings

- 作者：Xijun Hu, Li Wu｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.04226v1

> 命中：hit_abstract=['CATE']

### 背景/问题
For a planar elliptic Maxwell ring of $n$ equal particles and central mass $m$ (in units of one ring particle), we prove that for every $n\ge 8$ and eccentricity $0<e<1$, the terminal spatial mode $\lfloor n/2\rfloor$ sets the lower endpoint $b_n(e)$ of the large-mass stability interval. In the large-ring limit, however, the circular Maxwell threshold and the iterated elliptic limit $\lim_{e\downarrow 0}\lim_{n\to\infty}n^3/b_n(e)$ strictly disagree.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We also prove subthreshold instability for $0.98/n\le e<1$ and every $n\ge 8$, and exhibit an octagonal stability window whose scaled height $8e$ exceeds $L$.

### 13. Non-Gaussian 1/f Noise as a Probe of Correlated Skyrmion Dynamics in Magnetic Heterostructure

- 作者：Preet Kamal, Saroj Kumar Mishra, Sudeshna Samanta, Jyoti Ranjan Mohanty, Debangsu Roy｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**4.37**
- 链接：https://arxiv.org/abs/2612.04201v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Taking advantage of the anomalous Hall effect, we use low-frequency resistance fluctuations of the Hall voltage to study magnetisation dynamics at room temperature in Ta/Pt/[Pt/Co/Fe/Ir]$_5$/Pt multilayer hosting magnetic skyrmions. The noise power spectral density follows a $1/f^α$ dependence with $α\approx 1.7$ at all fields, so its spectral shape is insensitive to the magnetic texture.

### 方法
未在摘要中明确给出。

### 实验/数据
The noise power spectral density follows a $1/f^α$ dependence with $α\approx 1.7$ at all fields, so its spectral shape is insensitive to the magnetic texture.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results indicate correlated magnetization dynamics in the skyrmion phase and establish the second spectrum of the Hall noise as a sensitive electrical probe of skyrmion dynamics.

### 14. AnyH: One Action-Chunking Policy for Any Execution Horizon

- 作者：Guian Fang, Hai Ci, Mike Zheng Shou｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04360v1

### 背景/问题
Modern robot manipulation policies predict action chunks and execute a prefix before replanning. The execution horizon governs a fundamental deployment trade-off: short horizons exhaust their action queue when inference is delayed, whereas long horizons commit to outdated observations as the scene evolves.

### 方法
Existing chunking policies nevertheless fix the execution horizon during training, leaving one model unable to adapt as latency and scene speed change online. We present AnyH, a horizon-conditioned policy that turns the execution horizon into an explicit runtime command across the integer range $[2, H_{\max}]$, including off-menu lengths never seen during training. Evaluated across three policy backbones (A2A, Consistency Policy, and $π_{0.5}$) in simulation and on a physical Franka arm, our method matches or exceeds separately trained per-horizon specialists across all trained horizons while interpolating smoothly to untrained integer requests.

### 实验/数据
Existing chunking policies nevertheless fix the execution horizon during training, leaving one model unable to adapt as latency and scene speed change online. Evaluated across three policy backbones (A2A, Consistency Policy, and $π_{0.5}$) in simulation and on a physical Franka arm, our method matches or exceeds separately trained per-horizon specialists across all trained horizons while interpolating smoothly to untrained integer requests.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Its single-pass generator runs 11-12x faster than ten-step flow sampling, eliminates zero-success regimes across varying conveyor speeds and latencies, and completes 59 of 60 physical trials under injected inference delays.

### 15. The class number of $\mathbb{Q}(ζ_{512})^+$

- 作者：Jon Grantham, Michael J. Smith｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04342v1

### 背景/问题
We prove unconditionally that the field $\mathbb{Q}(ζ_{512})^+$ has class number $1$. We do this by introducing a new technique to compute the class number of totally real fields.

### 方法
未在摘要中明确给出。

### 实验/数据
We prove unconditionally that the field $\mathbb{Q}(ζ_{512})^+$ has class number $1$. We do this by introducing a new technique to compute the class number of totally real fields.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We use a result of Fukuda and Komatsu to exclude all primes less than this bound from dividing the class number.

### 16. Polarization Lifetime Reversals for Massive Vector Fields near Extremal Kerr Black Holes

- 作者：Peng Yang, Masataka Matsumoto, Xian-Hui Ge, Kilar Zhang｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04341v1

### 背景/问题
The two corotating vector dipole fundamentals of a massive Proca field on a Kerr black hole exchange their lifetime ordering infinitely often as extremality is approached for $Mμ=0.1$ and $0.2$, first near $a/M=0.996$. Building upon our prior studies of the extended Heun equations, we derive a Seiberg--Witten connection formula for all three polarizations.

### 方法
The two corotating vector dipole fundamentals of a massive Proca field on a Kerr black hole exchange their lifetime ordering infinitely often as extremality is approached for $Mμ=0.1$ and $0.2$, first near $a/M=0.996$.

### 实验/数据
The two corotating vector dipole fundamentals of a massive Proca field on a Kerr black hole exchange their lifetime ordering infinitely often as extremality is approached for $Mμ=0.1$ and $0.2$, first near $a/M=0.996$.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Combining its two fusion channels, the same formula gives the superradiant bound states.

### 17. Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation

- 作者：Yang Yi, Heqing Yang, Haojun Xu, Linjiang Huang, Si Liu｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04330v1

### 背景/问题
Robot manipulation requires reasoning about the geometry and articulation of a scene, yet the spatial assumptions behind candidate motions are often implicit. We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution.

### 方法
We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution. Rehearsal and execution evidence guides the retention and refinement of reusable scene assets, articulated models, and skills for recurring tasks.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Code is available at https://github.com/yy-yi/StageCraft

### 18. A proof-of-concept simulation study of detector-scattered coincidences for attenuation map estimation in plastic scintillator PET

- 作者：Satyam Tiwari, Sushil Sharma, Ermias Yitayew Beyene, Neha Chug, Eryk Czerwiński, Catalina Curceanu, Manish Das, Kavya Valsan Eliyan 等｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04326v1

### 背景/问题
Quantitative positron emission tomography (PET) requires attenuation correction, which in clinical practice relies on a computed tomography (CT) scan that adds radiation dose and must be converted to 511 keV. In plastic scintillators, Compton scattering is the dominant interaction at 511 keV, and inter-detector scatter events (DS-Coincidences), conventionally suppressed as noise, make up an estimated 50% of the detected prompt coincidences in the Modular Jagiellonian PET scanner.

### 方法
We propose to use them as a transmission-like source. A simplified (2D) Monte Carlo model of a plastic scintillator ring was benchmarked against a full-physics simulation and used to simulate 100 million annihilations for each of four activity distributions in a phantom with four inserts in air (attenuation coefficients 0.6 to 1.2 times that of water). The mean line integrals of the model agreed with the full simulation within 1%.

### 实验/数据
A simplified (2D) Monte Carlo model of a plastic scintillator ring was benchmarked against a full-physics simulation and used to simulate 100 million annihilations for each of four activity distributions in a phantom with four inserts in air (attenuation coefficients 0.6 to 1.2 times that of water). The mean line integrals of the model agreed with the full simulation within 1%.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Attenuation map estimation from detector-scattered coincidences is therefore feasible under idealized conditions; three-dimensional geometry, object scatter and source-dependent illumination (photon flux) must be addressed before clinical testing.

### 19. Rebalance to Retrieve: Closed-Loop Semantic Supplementation for Image-Text Matching

- 作者：Guangyuan Dong, Xuanbo Su, Yufei Luo, Haodong Jing, Jiaye Lin, Yuchao Hou, Rongchao Zhang, Jiaxin Liu 等｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04324v1

### 背景/问题
Image-text matching compares two representations tacitly assumed to describe the same content at comparable granularity. They usually do not: a caption names a handful of concepts while its image affords many more, or the reverse.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
CLoSS improves rSum by 6.2/6.1/8.7 on Flickr30K/MSCOCO-1K/MSCOCO-5K over a re-trained matched D2S-VSE baseline, consistent across all five seeds, adds 3.7 points on SugarCrepe, and by design leaves balanced pairs untouched.

### 结论/启示（面向电商发券、定价、营销算法等应用）
CLoSS improves rSum by 6.2/6.1/8.7 on Flickr30K/MSCOCO-1K/MSCOCO-5K over a re-trained matched D2S-VSE baseline, consistent across all five seeds, adds 3.7 points on SugarCrepe, and by design leaves balanced pairs untouched.

### 20. Output-sensitive Algorithms for Pareto sum

- 作者：Geri Gokaj, Luzie Marianczuk, Carina Truschel｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04317v1

### 背景/问题
The Pareto sum of two sets $A, B \subseteq \mathbb{R}^d$ is the Pareto front of their Minkowski sum $A+B$. It arises frequently when multi-criteria optimization algorithms combine partial solutions and is a major bottleneck in route planning.

### 方法
Recent work has led to a thorough understanding of the two-dimensional case, but beyond it many algorithmic and engineering approaches remain unexplored. We implement our algorithms alongside the state of the art and compare them in an extensive experimental study with up to six competing approaches.

### 实验/数据
On the engineering side, we show on real-world data that output-sensitivity matters in practice. We implement our algorithms alongside the state of the art and compare them in an extensive experimental study with up to six competing approaches. Sort \& Skip consistently outperforms the state of the art on both synthetic and real-world data while guaranteeing output-sensitive space.

### 结果
Sort \& Skip consistently outperforms the state of the art on both synthetic and real-world data while guaranteeing output-sensitive space.

### 结论/启示（面向电商发券、定价、营销算法等应用）
For small outputs, the other two algorithms turn their output-sensitive running time into speedups of orders of magnitude.

### 21. Sparse grids corrected by digital nets: optimal explicit sampling recovery of functions with bounded mixed derivative in $L_p$

- 作者：Bernd Käßemodel, Sebastian Neumayer, Tino Ullrich｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04302v1

### 背景/问题
We study the optimal recovery of functions from the Sobolev spaces $\mathbf W^r_p$ with bounded mixed derivative from finitely many function values, with the error measured in $L_p$, $1<p<\infty$. In $d$ variables every linear algorithm that only uses the $m$ nodes of a sparse grid loses a factor $(\log m)^{(d-1)/2}$ compared with the linear widths, which bound all linear sampling algorithms from below.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For $p\ne2$ the optimal order was, to our knowledge, not known before.

### 22. BinML: Detectability-Conditioned Anomaly Triage for Synthetic Roman-like Partial Light Curves

- 作者：Kunal Bhatia｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04300v1

### 背景/问题
Roman's Galactic Bulge Time-Domain Survey will yield more microlensing light curves than anyone can inspect, and their anomalies must be found while the events are in progress. We present BinML, a compact network that classifies partial Roman-like light curves in three bands into six classes, including one for detectable binary-lens anomalies.

### 方法
We present BinML, a compact network that classifies partial Roman-like light curves in three bands into six classes, including one for detectable binary-lens anomalies. On RMDC26, an independent simulation of the survey, the released model fails, mostly because our training seasons lack the survey's F146 observing pauses: per simulated event it flags 35.6% of single lenses.

### 实验/数据
On RMDC26, an independent simulation of the survey, the released model fails, mostly because our training seasons lack the survey's F146 observing pauses: per simulated event it flags 35.6% of single lenses.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Code, weights and artifacts are public.

### 23. Cadence: Regulating the Speculation Externality in LLM Serving

- 作者：Swapnil Gandhi, Christos Kozyrakis｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04294v1

### 背景/问题
Speculative decoding (SD) speeds up LLM inference: a small model drafts several tokens, which the target model verifies in one pass. Speculating for mean throughput hides a cost: every request in a batch waits through the same decode step, so one request's draft tokens can lengthen the step for all, while only requests whose draft tokens are accepted are repaid.

### 方法
Speculative decoding (SD) speeds up LLM inference: a small model drafts several tokens, which the target model verifies in one pass.

### 实验/数据
Cadence then fills the rest of each possible step within this limit with the draft tokens expected to add the most utility, using one offline acceptance curve, the same for every request, and runs the one that an operator's utility scores highest.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
On Qwen3-32B under high load (33.8 requests/s on average), Cadence raises throughput 1.30x over AR decoding and 1.26x over SGL-SD while cutting the regression rate, the share of requests that regress, from SGL-SD's 31.4% to 0.53%.

### 24. Cost-Dependent Decision Thresholds for Blocking Suspicious Transactions with Machine Learning

- 作者：Milton Alejandro Cuervo Ramirez, Oswald David Gutierrez Cortina, Diego Alejandro Rendon Suaza, Maria Bernarda Salazar Sanchez｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04292v1

### 背景/问题
The cost of approving a fraudulent transaction depends on its amount, whereas blocking and reviewing it entails an administrative expense that is also incurred for legitimate purchases. This asymmetry motivated a comparison between the fixed 0.5 cutoff, Bayes Minimum Risk (BMR), and a cost-weighted decision tree on the IEEE-CIS Fraud Detection dataset.

### 方法
未在摘要中明确给出。

### 实验/数据
This asymmetry motivated a comparison between the fixed 0.5 cutoff, Bayes Minimum Risk (BMR), and a cost-weighted decision tree on the IEEE-CIS Fraud Detection dataset. The experiment used 432 features and selected LightGBM from eight configurations by means of two internal temporal training windows. Its Platt calibrator was fitted on early validation data, and the policies were subsequently evaluated, without refitting, on 84,233 later transactions containing 2,960 frauds.

### 结果
This economic improvement is explained by the balance between avoided losses and additional reviews, although the probabilistic quality of Platt calibration did not retain on the test set the improvement observed during validation.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The findings support an amount-dependent decision rule under the adopted cost matrix, while their scope remains conditioned by the assumption of ideal intervention, the hypothetical administrative costs, and the historical consultation of aggregated labels from the final period.

### 25. Discrete Symmetry Resolved Spectral Universality at Large Spin

- 作者：Indranil Dey｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04290v1

### 背景/问题
We study the large spin spectrum of bosonic unitary 2d CFTs at fixed $c>1$ with a discrete spectrum, a unique normalizable vacuum and faithful discrete finite global symmetries, assuming strictly positive non-vacuum twist gaps in all defect sectors, including the untwisted sector. For invertible non-anomalous, anomalous, and non-invertible symmetries, we show that the spectral density of spin-$J$ Virasoro primaries in each symmetry-resolved sector exhibits a universal Cardy-like asymptotic behaviour at large spin scaling as $\frac{1}{\sqrt{2J}}\exp\left(4π\sqrt{\frac{(c-1)J}{24}}\right)$ with a sector and central charge dependent prefactor, while smeared against a half-twist window $[h_*-λ,h_*+λ]$ that lies at or above $(c-1)/24$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The twist gaps in all symmetry-resolved and defect sectors for the three types of symmetries considered are proved to be bounded above by $(c-1)/12$.

### 26. Extrema of Linear Functions on Orthogonal Groups

- 作者：Dan Comănescu｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04285v1

### 背景/问题
We study the local and global extrema of linear functions $f^M(R)=\operatorname{tr}(MR)$ on the orthogonal group $O(n)$. Using the Hessian of the restricted function, we characterize local minimizers and maximizers through the eigenvalues of the symmetric matrix $MR$ and show that every local extremizer is global on its connected component.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The results are illustrated for the trace function and for linear functions generated by rank-one matrices.

### 27. Free energy of single-layer neural networks: General bounds beyond convexity and an exact Gaussian-mixture formula

- 作者：Francesco Camilli, Pierluigi Contucci, Federica Gerace, Emanuele Mingione｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04281v1

### 背景/问题
We derive variational upper bounds on the free entropy of single-layer neural networks trained on Gaussian inputs, as the number of examples and weights grow in fixed proportion. The bounds cover bounded Lipschitz losses, including nonconvex losses, and hold uniformly over all deterministic weight priors supported on a sphere.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
This gives an exact formula for the limiting free energy and yields training and test errors under the stated assumptions on the variational optimizers.

### 28. The Mosseri-Sadoc tiles in the golden module: every inflation rule, an inflation matrix without a tiling, and dodecahedra that fill $τ^{-2}$ of space

- 作者：Miguel E. Pérez Ibarra, Jaziel Flores Rodríguez｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04278v1

### 背景/问题
The four composite tiles of Mosseri and Sadoc tile space with icosahedral symmetry and inflate by the golden ratio $τ$. Their inflation is known as a $4\times4$ matrix, fixed by volume and Dehn invariant, and as a decorated rule in the projection class.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
It puts a unit dodecahedron in every second-order supertile that can contain one; these dodecahedra are disjoint and occupy exactly the fraction $τ^{-2}$ of space.

### 29. Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization

- 作者：Yangchengyu Zhou, Yuhang Zhou, Lisha Ji, Zhiping Wu, Wenbin Li｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04275v1

### 背景/问题
Deploying vision-language models (VLMs) on memory-constrained GPUs motivates extremely low-bit KV cache quantization. In block-wise quantization of cached keys, the tokens in a block share a scale, so a single token can enlarge the quantization step size of the entire block, and the same key is reconstructed more or less accurately depending on which tokens share its block.

### 方法
Deploying vision-language models (VLMs) on memory-constrained GPUs motivates extremely low-bit KV cache quantization. We therefore propose Correction-Aware Token Regrouping (CATR), which optimizes scale sharing through token exchanges between blocks, guided by their estimated effect on the attention-layer output error after Jensen correction. Under a matched 2-bit configuration, it achieves the highest average accuracy on all three models.

### 实验/数据
CATR requires no training or calibration data and leaves the quantization bitwidth and KV cache storage unchanged.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Under a matched 2-bit configuration, it achieves the highest average accuracy on all three models.

### 30. When Structure Hurts and Meaning Helps: Auditing the Gemma 4 Code Graph for Bug Localization

- 作者：Ayesha Shahzad｜年份：2026｜发布时间：2026-12-02｜来源：arxiv｜相关度分：**2.37**
- 链接：https://arxiv.org/abs/2612.04270v1

### 背景/问题
The Gemma 4 Developer Agent competition ships a code graph and 256-dimensional node embeddings for every task, together with three agent tools built on them. We ask: do these structures help find the functions a fix has to edit?

### 方法
In contrast, embedding the issue text with an off-the-shelf model (EmbeddingGemma-300m) puts a gold file in the top 10 for 96.6% of tasks (keyword search: 83.8%; p = 0.0001), and fusing it with keyword search puts a gold function in the top 10 for 71.8% (keyword search: 54.7%; p < 0.0001).

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The bottleneck for small local agents on these tasks is semantic matching of plain-language issues, not graph navigation.
