# CausalRadar 日报 - 2026-12-25

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. The self-consistent rho: vector meson scattering at large $N$

- 作者：Jan Albert, Johan Henriksson, Leonardo Rastelli, Alessandro Vichi｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**7.00**
- 链接：https://arxiv.org/abs/2612.41357v1

> 命中：hit_scenario=['ads']；hit_abstract=['CATE']

### 背景/问题
We extend the bootstrap program for large $N$ QCD to the scattering of rho mesons, particles of spin one and the lightest mesons above the Goldstone-boson pions. In contrast with pion scattering, mesons of all quantum numbers appear as intermediate states.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We discuss the evidence and how the question can be settled.

### 2. Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions

- 作者：Shengqiong Wu, Michael Ying Yang, Long Chen, Angela Dai, Ranjay Krishna, Hao Fei｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.41457v1

> 命中：hit_scenario=['ads']

### 背景/问题
Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act.

### 方法
Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit scene graphs, so it is not evident when an explicit scene graph is worth building. For construction, foundation models supply the vocabulary and the commonsense knowledge, whereas associating entities across observations and updating their states remain open. For use, controlled comparisons show that scene graphs contribute to retrieval, question answering, generation, and simulated navigation, and in the few studies that test it, a model that reads the scene graph alone scores lower than one that reads the raw input.

### 实验/数据
For each task, we ask whether a scene graph keeps all the information that the task needs, which we call state sufficiency, and how far published experiments show it.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We conclude that explicit scene graphs remain worth maintaining for content that has to be checked independently of a foundation model, queried over time, edited, or reused across tasks.

### 3. Automating Coherent-Error Compensation with a Learned Quantum Compiler

- 作者：Zian Wang, Himanshu Gupta｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.41425v1

> 命中：hit_scenario=['ads']

### 背景/问题
Coherent errors can accumulate rapidly in quantum circuits; effective compensation requires deciding what hardware behavior to measure and how those measurements should modify a target circuit. Existing context-aware compilers rely on manually chosen diagnostics and hand-derived correction rules that may require redesign when hardware changes.

### 方法
We present a learning-based quantum compiler that jointly learns what to measure on the hardware and how to use those measurements to correct a target circuit. The model supports end-to-end training from measured circuit-quality feedback, without requiring noise-model parameters or oracle probe/correction labels. Separately, a reduced-budget experiment demonstrates that live QPU measurements can train the model from random initialization, improving fidelity over no correction on all 32 held-out circuits.

### 实验/数据
Separately, a reduced-budget experiment demonstrates that live QPU measurements can train the model from random initialization, improving fidelity over no correction on all 32 held-out circuits.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Separately, a reduced-budget experiment demonstrates that live QPU measurements can train the model from random initialization, improving fidelity over no correction on all 32 held-out circuits.

### 4. A Progressively Compensated Linear Indexer for Sparse Attention

- 作者：Gramsci Li, Heng Xu, Lele Yang, Zhu Meng, Fei Su, Zhicheng Zhao｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.41318v1

> 命中：hit_scenario=['ads']

### 背景/问题
A few index heads can identify which keys deserve full scoring even when those heads cannot reliably select the final attention set. We exploit this difference in the Progressively Compensated Linear Indexer (PCLI).

### 方法
A few index heads can identify which keys deserve full scoring even when those heads cannot reliably select the final attention set.

### 实验/数据
The variant PCLI$^\dagger$ restores nonlinear responses on successively smaller pools, prioritizing heads whose residuals varied most across keys in the preceding block.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results suggest that a small subset of heads can guide pruning even when final selection still requires all heads.

### 5. Classical Obfuscation of Quantum Channels

- 作者：Atul Mantri｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.41419v1

> 命中：hit_abstract=['CATE']

### 背景/问题
We construct a reusable, non-interactive classical obfuscator for all polynomial-size quantum circuits in the classical oracle model, assuming post-quantum one-way functions. An obfuscated program consists of a public string and hidden classical functions queried in superposition.

### 方法
We construct a reusable, non-interactive classical obfuscator for all polynomial-size quantum circuits in the classical oracle model, assuming post-quantum one-way functions. Under our assumption, our obfuscator thus satisfies an oracle-model analogue of best-possible obfuscation among classical programs. In the classical oracle model, a reusable quantum state of superlogarithmic size is necessary and sufficient to achieve security without conjugate queries, assuming post-quantum one-way functions.

### 实验/数据
We prove simulation-based security relative to an ideal functionality that answers forward, inverse, and complex-conjugate queries to a random Stinespring dilation of the channel. In the plain model, even with conjugate queries, no correct classical obfuscator achieves simulation-based security for an explicit family of one-qubit phase gates.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For this family, correct plain-model iO implies post-quantum one-way functions.

### 6. A Privacy-Preserving Framework using Non-Interactive Proofs of Knowledge for End-to-End Secure Authentication in Open Banking

- 作者：Dong Bui-Huu, Thang Trinh-Cao, Vinh Pham-An, Tan Le-Nhat, Khuong Nguyen-An｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.41413v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Open Banking exposes customer-permissioned accounts to licensed third parties through application programming interfaces (APIs), yet customers often authenticate with stored passwords or bearer artifacts that impersonate their holder when stolen. NIPoK-SE is a privacy-preserving framework that removes this class of credential: the customer proves knowledge of a long-term secret with a Schnorr non-interactive proof of knowledge (NIPoK) over edwards25519, and the bank stores only the public key, so, under the discrete-logarithm assumption in the random oracle model, a credential-database leak yields no impersonation capability.

### 方法
NIPoK-SE is a privacy-preserving framework that removes this class of credential: the customer proves knowledge of a long-term secret with a Schnorr non-interactive proof of knowledge (NIPoK) over edwards25519, and the bank stores only the public key, so, under the discrete-logarithm assumption in the random oracle model, a credential-database leak yields no impersonation capability. Formal assurance spans three tiers: the $Σ$-protocol core is machine-checked in EasyCrypt, the composed authentication step is bounded in CryptoVerif, and all seven end-to-end ProVerif queries hold; the models omit the prover identifier.

### 实验/数据
NIPoK-SE is a privacy-preserving framework that removes this class of credential: the customer proves knowledge of a long-term secret with a Schnorr non-interactive proof of knowledge (NIPoK) over edwards25519, and the bank stores only the public key, so, under the discrete-logarithm assumption in the random oracle model, a credential-database leak yields no impersonation capability.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Over six replicate blocks, NIPoK-SE serves 83-87 journeys/s at the testbed limit, like the application-layer signature baselines, and 1.2-4.6 times password login, depending on its Argon2id parameters, with median 99th-percentile latency below 120 ms across the 30-60% operating band, without emulated wide-area delay.

### 7. Classifying transversal non-Clifford gates on quantum LDPC codes via cohomology operation and topology: generating the full diagonal Clifford hierarchies

- 作者：Po-Shen Hsin, Ryohei Kobayashi, Guanyu Zhu｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.41411v1

> 命中：hit_abstract=['CATE']

### 背景/问题
We develop a classification of the constant-depth logical gates of quantum low-density parity-check (qLDPC) codes that arise from cohomology operations and topology. Its guiding principle is that a gate is determined by two pieces of data: the cohomology operation, which fixes the operator and the type of intersection of logical membranes that it counts, and the underlying topology.

### 方法
We develop a classification of the constant-depth logical gates of quantum low-density parity-check (qLDPC) codes that arise from cohomology operations and topology.

### 实验/数据
Its guiding principle is that a gate is determined by two pieces of data: the cohomology operation, which fixes the operator and the type of intersection of logical membranes that it counts, and the underlying topology.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
A similar generalization to asymptotically good codes is presented in a companion paper.

### 8. New irrational 2d CFTs from boundary bootstrap

- 作者：Dalimil Mazáč, Zechuan Zheng｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.41365v1

> 命中：hit_abstract=['CATE']

### 背景/问题
We identify five new candidate compact unitary two-dimensional conformal field theories with only Virasoro chiral symmetry at four central charges between 1 and 1.18. The smallest central charge we find is $c\approx 1.1175253$, lower than any previously known example with $c>1$.

### 方法
We identify five new candidate compact unitary two-dimensional conformal field theories with only Virasoro chiral symmetry at four central charges between 1 and 1.18. Aided heavily by AI models, we start from the truncated Virasoro four-point bootstrap on a line to identify candidate boundary conditions. We identify a pair of RG flows from the five-state parafermion and its orbifold at $c=8/7$ to this theory.

### 实验/数据
We identify five new candidate compact unitary two-dimensional conformal field theories with only Virasoro chiral symmetry at four central charges between 1 and 1.18. The procedure predicts a wealth of highly accurate bulk and boundary CFT data. The spectral data of the lowest-$c$ candidate strongly suggest a generalized symmetry with Ising fusion rules.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Tensor network renormalization gives spectra in close agreement with the bootstrap predictions.

### 9. A Unified Framework for Efficient Simulation of Linear and Nonlinear Vibronic Spectra

- 作者：Andrea Bianchi, Julien Bloino｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.41360v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Computational spectroscopy generally relies on theoretical models and computational protocols developed for specific experimental techniques. Extending simulations to new experimental setups may therefore require dedicated theoretical derivations and implementations, even when the underlying physical processes are similar.

### 方法
Computational spectroscopy generally relies on theoretical models and computational protocols developed for specific experimental techniques. Here, we present a unified time-dependent framework for the simulation of linear and nonlinear vibronic spectra within the harmonic approximation. The framework is implemented in an open-source package, ARIES, where calculations are defined by providing electronic-structure data, specifying the sequence of light--matter interactions, the experimental conditions, and the desired spectroscopic quantity.

### 实验/数据
Computational spectroscopy generally relies on theoretical models and computational protocols developed for specific experimental techniques. Extending simulations to new experimental setups may therefore require dedicated theoretical derivations and implementations, even when the underlying physical processes are similar. Here, we present a unified time-dependent framework for the simulation of linear and nonlinear vibronic spectra within the harmonic approximation.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results demonstrate how different spectroscopic experiments can be investigated within a single theoretical and computational framework.

### 10. Learning to Trade Efficiently with Financial World Models

- 作者：Humzah Merchant, Bradford Levy, Randall Balestriero｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.41421v1

> 命中：hit_abstract=['policy learning']

### 背景/问题
Given a fixed compute budget, can learning to predict the world outperform directly learning to act in it? We investigate this question in financial markets, where decision-making decomposes into predicting market outcomes and optimizing a portfolio given that knowledge.

### 方法
We introduce LeJEPA-WM, a financial world model that autoregressively predicts pretrained, frozen market representations, and subsequently train a lightweight policy head to maximize portfolio Sharpe ratio net of transaction costs. Across ten years of backtesting with a robust transaction cost model, our approach achieves higher out-of-sample Sharpe ratios than both direct supervision and a return-prediction baseline at a fraction of their training compute at their largest evaluated compute budgets.

### 实验/数据
未在摘要中明确给出。

### 结果
Given a fixed compute budget, can learning to predict the world outperform directly learning to act in it?

### 结论/启示（面向电商发券、定价、营销算法等应用）
Across ten years of backtesting with a robust transaction cost model, our approach achieves higher out-of-sample Sharpe ratios than both direct supervision and a return-prediction baseline at a fraction of their training compute at their largest evaluated compute budgets.

### 11. WAM Beats VLA on Most Tasks in a Controlled Comparison

- 作者：Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan 等｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41454v1

### 背景/问题
Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder.

### 方法
Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder.

### 实验/数据
Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. The gap also widens with more data: on RoboCasa, doubling the demonstrations while halving the epochs raises W-WAM success from 60.25% to 64.92%, while Q-VLA declines from 57.25% to 51.50%. The advantage comes from video supervision: it raises success by 10.65-16.00 points across six benchmark and data-scale settings, and without it W-WAM trails Q-VLA in all six.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Code repository: https://github.com/iPPLab/WAM-vs-VLA

### 12. StreamFork: Ultra-Fast Parallel Streaming Video Reasoning

- 作者：You Qin, Bobo Li, Roger Zimmermann, Hao Fei｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41453v1

### 背景/问题
Streaming video assistants decide at every update whether to stay silent, record or reply, but replies are rare, so their cost is dominated by waiting. Common proactive designs call the answer generator for each waiting decision, and separate monitors for concurrent requests re-encode the same frames.

### 方法
We present StreamFork, a dual-system framework for parallel streaming video reasoning.

### 实验/数据
未在摘要中明确给出。

### 结果
With a visual 4B monitor, StreamFork improved all four proactive benchmarks with 41.4% to 99.4% fewer calls to OneStreamer-4B and raised OmniMMI-PA first-alert accuracy from 50.5% to 64.0%.

### 结论/启示（面向电商发券、定价、营销算法等应用）
It cut service time per update by 3.53$\times$ on ProactiveVideoQA, and shared encoding made monitoring 8.36$\times$ faster with 16 concurrent requests.

### 13. RSIBench: Can AI Agents Improve Their Own Harnesses?

- 作者：Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, Weichu Xie, Hao Zhang, Yiwen Xie, Zhishang Xiang, Junwen Miao 等｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41450v1

### 背景/问题
Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop.

### 方法
As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop. At each round, an agent uses task trajectories to revise its open-source Pi harness, while the model weights remain fixed. The agent then uses the revised harness to solve tasks and propose the next revision.

### 实验/数据
Code and data are available on the project page: https://rsigym.org/

### 结果
Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. But can today's agents improve their own harnesses? To answer these questions, we introduce RSIBench, a benchmark that tests whether agents can improve their own harnesses.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Code and data are available on the project page: https://rsigym.org/

### 14. Motion World Models for Robot Control

- 作者：Xiang Li, Yichi Zhang, Kanchana Ranasinghe, Ryan Burgert, Michael S. Ryoo｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41448v1

### 背景/问题
We introduce Motion World Models (MWMs), a framework for language-conditioned robot control that jointly predicts future RGB frames, dense pixel motion, and relative depth with RGB-only visual conditioning. MWMs adapt a pretrained image-text-to-video diffusion model into a Motion Dreamer.

### 方法
We introduce Motion World Models (MWMs), a framework for language-conditioned robot control that jointly predicts future RGB frames, dense pixel motion, and relative depth with RGB-only visual conditioning. MWMs adapt a pretrained image-text-to-video diffusion model into a Motion Dreamer. Our joint training design makes effective use of the pretrained diffusion model, enabling adaptation with limited data and modest fine-tuning.

### 实验/数据
Our joint training design makes effective use of the pretrained diffusion model, enabling adaptation with limited data and modest fine-tuning.

### 结果
Joint motion and depth prediction also improves the quality of predicted RGB frames.

### 结论/启示（面向电商发券、定价、营销算法等应用）
We release the code and models at https://lostxine.github.io/MWMs/.

### 15. Calabi's Conjectures for Hypersurfaces

- 作者：Niels Martin Møller｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41446v1

### 背景/问题
In 1965, Calabi conjectured that all complete smooth minimal hypersurfaces $Σ^n$ in $\mathbb{R}^{n+1}$ are unbounded, and if nonflat have unbounded projections on every $(n-1)$-dimensional subspace of $\mathbb{R}^{n+1}$, later known as the Calabi-Yau problem for hypersurfaces. For surfaces, $n=2$, Jorge-Xavier in 1980 and Nadirashvili in 1996 gave counterexamples, via holomorphic functions, but the general hypersurface case has remained open.

### 方法
The most technical of the constructions were discovered with the help of publicly available AI models, and Lean formalization of the results is made available.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The most technical of the constructions were discovered with the help of publicly available AI models, and Lean formalization of the results is made available.

### 16. Near-Minimum Cuts and Minimum Cuts in Weighted Graphs: Structure and Deterministic Linear-Time Algorithms

- 作者：Mu-Xia Sun｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41440v1

### 背景/问题
By the classical cactus theorem, the vertices of a weighted undirected graph can be arranged on a circle so that each side of every minimum cut forms an arc. A single circular order may no longer suffice even for cuts arbitrarily close to the minimum.

### 方法
Our approach yields deterministic linear-time algorithms for three classical cut problems. For either partition, we can identify a separating cut in constant time for any two vertices in different classes. The linear-time bounds for all three problems hold in two models of computation.

### 实验/数据
未在摘要中明确给出。

### 结果
This improves on a randomized near-linear-time algorithm for a narrower range of cut weights.

### 结论/启示（面向电商发券、定价、营销算法等应用）
This running time is optimal even on paths.

### 17. ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies

- 作者：Sooyoung Kim, Nicolas Dickenmann, Sai Haneesh Allu, Daniel Wu, Jack Xu, Ankit Goyal｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41434v1

### 背景/问题
Recent work shows that agents based on large language models can act as robot policies that plan movements and adapt them through visual feedback. These results use robots with parallel grippers, and it remains unclear whether the approach extends to dexterous manipulation, where an agent must coordinate multiple joints across the arms, hands and torso.

### 方法
Recent work shows that agents based on large language models can act as robot policies that plan movements and adapt them through visual feedback. These results use robots with parallel grippers, and it remains unclear whether the approach extends to dexterous manipulation, where an agent must coordinate multiple joints across the arms, hands and torso. We present ProDigi, an agentic policy for bimanual dexterous manipulation.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
On the physical robot, ProDigi succeeds zero-shot in 12 of 15 trials across five tasks, including sorting waste and stacking bowls.

### 18. MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution

- 作者：Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41428v1

### 背景/问题
Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection to diagnose failures and propose prompt mutations.

### 方法
Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection to diagnose failures and propose prompt mutations. We propose Multi-Objective GEPA (MO-GEPA), which extends GEPA's Pareto-based optimization with Pareto-aware candidate selection and a diversity-aware archive to discover and retain distinct accuracy--cost trade-offs.

### 实验/数据
Evaluations across three tasks and two open-weight models show that all three MO-GEPA variants achieve better noisy R2 (nR2) and optimistic and pessimistic hypervolume than MO-CAPO and NSGA-II-PO in five of six model--dataset settings. Its selected prompts also remain non-dominated on test data in 12 of 18 runs, compared with 7 for the Pareto-based variant.

### 结果
Evaluations across three tasks and two open-weight models show that all three MO-GEPA variants achieve better noisy R2 (nR2) and optimistic and pessimistic hypervolume than MO-CAPO and NSGA-II-PO in five of six model--dataset settings.

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results highlight the potential of reflective prompt evolution for multi-objective optimization and demonstrate the value of diversity preservation in producing compact, practical accuracy--cost trade-offs.

### 19. Degree fluctuations in the dense regime of dynamic scale-free percolation

- 作者：Rajat Subhra Hazra, Nikolai Kriukov, Michel Mandjes, Moritz Otto｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41422v1

### 背景/问题
We study two stationary dynamic versions of a long-range inhomogeneous random graph on $\mathbb Z^d$. The two models have the same distribution at each fixed time but differ fundamentally in their temporal dynamics.

### 方法
The two models have the same distribution at each fixed time but differ fundamentally in their temporal dynamics. In the first model, the vertex labels and all edges are refreshed simultaneously at the epochs of a Poisson process. In the second model, the vertex labels remain fixed.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
At and above the threshold, only the dynamic edge component survives on the central-limit scale.

### 20. Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss

- 作者：Mehmet Iscan｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41406v1

### 背景/问题
Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone.

### 方法
Large language model (LLM) coding agents retrieve records of earlier issues as memory.

### 实验/数据
The rule was evaluated offline on outputs of Qwen3.5-4B and Qwen2.5-1.5B for 274 faulty MBPP+ and 108 HumanEvalFix functions.

### 结果
Records only describing the fault gave the smaller LLM no such significant gain.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Memory can add solutions within a preset loss limit, without learning which records to trust.

### 21. Discriminative Flow Matching: A Teacher-Guided Feature Regularize

- 作者：Om Govind Jha, Manoj Bamniya, Ayon Borthakur｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41405v1

### 背景/问题
We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning. We introduce Discriminative Flow Matching (DFM), pairing a strongly augmented student representation with a weakly augmented exponential-moving-average (EMA) teacher representation.

### 方法
Furthermore, after recovery fine-tuning under quantization and structured pruning without re-indexing existing database embeddings, DFM achieves $55.67\pm0.70\%$ mean un-reindexed top-1 retrieval accuracy ($67.00\pm0.79\%$ with 4-bit weights and 8-bit activations) across a 50/50 mixed database, preserving higher mean-centered cosine alignment (0.82) and lower cross-model bias ($34.54\pm0.80\%$) than standard regularizers. Finally, training DFM and Mixup-CutMix separately and averaging their predicted probabilities avoids the interference seen under joint training, outperforming both standalone models and joint training on all three tested benchmarks.

### 实验/数据
We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning. A conditional vector field is trained along linear interpolations between the two representations, while a sample-dependent scalar gate scales the predicted residual and an endpoint constraint couples the refined representation to the teacher target. Furthermore, after recovery fine-tuning under quantization and structured pruning without re-indexing existing database embeddings, DFM achieves $55.67\pm0.70\%$ mean un-reindexed top-1 retrieval accuracy ($67.00\pm0.79\%$ with 4-bit weights and 8-bit activations) across a 50/50 mixed database, preserving higher mean-centered cosine alignment (0.82) and lower cross-model bias ($34.54\pm0.80\%$) than standard regularizers.

### 结果
Across evaluations on CIFAR-100, CUB-200, FGVC-Aircraft, and Stanford Cars and in ViT-Base scaling, DFM improves over the baseline on most benchmarks, lowers expected calibration error (ECE) on pretrained fine-grained benchmarks, and degrades more gently than Mixup-CutMix, label smoothing, and the baseline under zero-shot structured MLP-channel pruning on CUB-200, FGVC-Aircraft, and CIFAR-100. Finally, training DFM and Mixup-CutMix separately and averaging their predicted probabilities avoids the interference seen under joint training, outperforming both standalone models and joint training on all three tested benchmarks.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Finally, training DFM and Mixup-CutMix separately and averaging their predicted probabilities avoids the interference seen under joint training, outperforming both standalone models and joint training on all three tested benchmarks.

### 22. Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses

- 作者：Muchan Deng, Xiaoyu Zhang, Shuai Wang, Chao Shen｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41397v1

### 背景/问题
A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier.

### 方法
Prior work has proposed defenses for such components, but most apply to a single carrier. To study this attack surface systematically, we specify the threat model and build CrossCraft, an automated red-teaming framework. Across all three carrier pairings, the attacks constructed by CrossCraft succeed in 50.8% of the runs on a held-out model, both components of every pair evade the state-of-the-art detectors for their carriers, and the completion rate of the modified components on their original tasks drops by only 2.8% in absolute terms.

### 实验/数据
未在摘要中明确给出。

### 结果
Across all three carrier pairings, the attacks constructed by CrossCraft succeed in 50.8% of the runs on a held-out model, both components of every pair evade the state-of-the-art detectors for their carriers, and the completion rate of the modified components on their original tasks drops by only 2.8% in absolute terms.

### 结论/启示（面向电商发券、定价、营销算法等应用）
We therefore call on the community to recognize this emerging attack surface and develop defenses against harmful interactions across carriers.

### 23. New scattered pentanomials, quadrinomials, trinomials and maximum $h$-scattered subspaces

- 作者：Alessandro Giannoni｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41396v1

### 背景/问题
We study $\mathbb{F}_q$-subspaces of $\mathbb{F}_{q^n}^r$ parametrized by sums of iterates of a semilinear map $P$ with coefficients in $\mathbb{F}_{q^n}$. For $r=2$, $n=2t$ and $t\ge3$ we characterize when $\{uz+Pz\}$ is maximum scattered.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
If $\gcd(h+1,t)=1$ and $t\ge h+2$, our subspaces for $n=(h+1)t$ are indecomposable and hence inequivalent to any nontrivial direct sum.

### 24. A criterion for the concentration of zeros of orthogonal polynomials on the unit circle, and random Verblunsky coefficients

- 作者：Dmitry Zaporozhets｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41390v1

### 背景/问题
Let $Φ_n$ be the monic orthogonal polynomials of a nontrivial probability measure on the unit circle $\mathbb{T}$, and let $(α_n)_{n\ge0}$ be its Verblunsky coefficients. All the zeros of $Φ_n$ lie in the unit disc.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The criterion also implies Simon's conjecture: for every stationary ergodic sequence of Verblunsky coefficients that are not almost surely zero, the density of zeros exists almost surely as a non-random measure on $\mathbb{T}$.

### 25. Analytic Full-Shape Primordial Bispectrum from Fermion Loop at Finite Chemical Potential

- 作者：Jingtao You, Linghao Song, Hong-Jian He, Xingang Chen, Yi Wang｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41389v1

### 背景/问题
Computing the full primordial bispectrum generated by fermion loops at finite chemical potential has been a longstanding challenge. We derive for the first time an analytic representation of the full bispectrum induced by Majorana or Dirac fermion triangle loops with nonzero chemical potential, such as those generated by right-handed neutrinos.

### 方法
We identify oscillatory CC signals along three directions in the full shape function, which contains substantially richer information than the squeezed limit.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We identify oscillatory CC signals along three directions in the full shape function, which contains substantially richer information than the squeezed limit.

### 26. Collective Dynamics and Transitions of Market States in Eigen-Entropy Space

- 作者：Abbinav Sankar Kailasam, Priyanshu Raj, Khushboo Srivastava, Hirdesh K. Pharasi, Anirban Chakraborti｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41379v1

### 背景/问题
A rising stock index can mask changes in how closely individual stocks move together. We study how this synchronisation evolves before, during and after market declines in a fixed panel of 347 S&P 500 stocks from 2001 to November 2026.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These configurations provide a coarse-grained description of how collective behaviour evolves across market conditions.

### 27. Particle-based partial transpose and negativity for indistinguishable particles

- 作者：Federico Petrovich, R. Rossignoli, M. Cerezo｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41374v1

### 背景/问题
We introduce a particle-based negativity for indistinguishable bosons and fermions that certifies correlations beyond convex mixtures of condensates or Slater determinants directly from few-body reduced density matrices (RDMs). We establish bounds on the negativity that account for particle statistics and the particle number of the parent many-body state.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We further prove strong monotonicity under particle-number-preserving passive fermionic linear optics and characterize the occupation and coherent pair-transfer contributions to the two-body negativity of paired states.

### 28. A spectator-oscillator proof of a spectral gap for the bosonic Moore-Read parent Hamiltonian

- 作者：Alexander Seidel, Xiang Tang｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41373v1

### 背景/问题
In this work, we introduce a spectator-oscillator formalism to study the spectral gap problem for fractional quantum Hall parent Hamiltonians. Specifically, we apply this formalism in detail to the parent Hamiltonian of the bosonic Moore-Read state at filling $ν=1$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Finally, we announce a uniform lower bound of $1/100$ on the planar gap of the fermionic Moore-Read parent Hamiltonian at filling $ν=1/2$.

### 29. Complete photonic band gap in silica glass

- 作者：Hyoseok Park｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41370v1

### 背景/问题
A complete photonic band gap forbids light propagation in all directions and for both polarizations. So far the lowest refractive index for which such a gap has been calculated is 1.55.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We also show that at weak contrast the gap width of any structure with features on the scale of the wavelength is at most of order the square of the contrast, up to a logarithmic factor.

### 30. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

- 作者：Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang, Chunyang Li, Xikai Liu 等｜年份：2026｜发布时间：2026-12-24｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.41368v1

### 背景/问题
Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages.

### 方法
We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. Second, Scale aggregates 1,000+ open-source Model Context Protocol (MCP) services into the verifiable RSI-Task Galaxy (10,000+ tasks) and grows a combinatorially diverse RSI-Harness Galaxy.

### 实验/数据
未在摘要中明确给出。

### 结果
We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. At test time on DeepSeek-V4.1-Flash-1017, plug-and-play evolution atop ReAct lifts AutomationBench (+6.33 pp), MCPMark Verified (+5.51 pp), and SkillsBench (+4.79 pp), and reproduces gains on Codex (avg. At collection scale, bounded evolution lifts training-pool coverage from 52.4% at $h_0$ to 79.5% (+27.1 pp across $h_1$--$h_5$, vs.

### 结论/启示（面向电商发券、定价、营销算法等应用）
56.55) - under native harnesses.
