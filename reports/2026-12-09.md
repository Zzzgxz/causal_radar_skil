# CausalRadar 日报 - 2026-12-09

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. A Note on "Equilibrium Identification and Selection in Finite Games": Counterexamples to Completeness and a Corrected Termination Certificate

- 作者：Hyunwoo Lee, Robert Hildebrand｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**11.00**
- 链接：https://arxiv.org/abs/2612.13689v1

> 命中：hit_scenario=['pricing']；hit_title=['CATE']；hit_abstract=['pricing']

### 背景/问题
Crönert and Minner (2024, Operations Research) propose the exhaustive sample generation method (eSGM), a column-and-row generation algorithm for finite games. They claim that it returns all Nash equilibria upon termination, and their equilibrium selection procedure relies on this claim.

### 方法
Crönert and Minner (2024, Operations Research) propose the exhaustive sample generation method (eSGM), a column-and-row generation algorithm for finite games. We identify where the proof fails, replace the candidate subproblem by a pricing problem over beliefs, and prove that the corrected eSGM returns exactly the set of Nash equilibria.

### 实验/数据
未在摘要中明确给出。

### 结果
In a nondegenerate two-player knapsack game with three items, the eSGM, started from their initialization, returns only a pure equilibrium and misses two mixed equilibria, one of which is better for both players.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Since deciding whether a sample contains the supports of all equilibria is coNP-hard, any polynomial-time termination test that never accepts an incomplete sample must, unless P = NP, sample more strategies than necessary on some games.

### 2. The Carbon Cost of Computing: AI, Data Externalities, and Climate Policy

- 作者：Julia M. Schmidt｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**7.00**
- 链接：https://arxiv.org/abs/2612.13560v1

> 命中：hit_scenario=['pricing']；hit_abstract=['pricing']

### 背景/问题
How does AI adoption affect emissions and optimal carbon pricing? We develop a dynamic general-equilibrium model in which AI services are produced using carbon-intensive compute and unpriced, household-generated data.

### 方法
We develop a dynamic general-equilibrium model in which AI services are produced using carbon-intensive compute and unpriced, household-generated data. Calibrating the model to the United States, we find that AI raises emissions across all productivity scenarios.

### 实验/数据
We develop a dynamic general-equilibrium model in which AI services are produced using carbon-intensive compute and unpriced, household-generated data. A government required to introduce a carbon tax while market power and the data externality remain uncorrected faces a trade-off: carbon taxation reduces climate damages but further restricts the productive use of AI. Combining carbon pricing with a subsidy correcting the GenAI markup and a payment for household-generated data generates welfare gains equivalent to \$152 billion in annual U.S.

### 结果
At the first best, emissions increase by 6.3-22.9 percent, while the social cost of carbon rises to \$24-\$32 per tonne for domestic damages and \$121-\$137 for global damages.

### 结论/启示（面向电商发券、定价、营销算法等应用）
consumption.

### 3. Do Investment Allocations Add Predictive Information About GDP Share Changes?

- 作者：Stephanie Daniella Hernandez Prado, Ha Nguyen, Elena Yin, Yuning Bao｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.13550v1

> 命中：hit_scenario=['recommendation']

### 背景/问题
This study investigates whether sectoral capital investment allocations provide additional predictive information about changes in Canadian provincial GDP shares. Using 170 province-year observations from 2008 to 2024, we fit multinomial logistic and linear LASSO models for the direction and magnitude of share changes, respectively, and construct a non-cooperative investment game between Alberta and Ontario.

### 方法
Using 170 province-year observations from 2008 to 2024, we fit multinomial logistic and linear LASSO models for the direction and magnitude of share changes, respectively, and construct a non-cooperative investment game between Alberta and Ontario. The magnitude model reduces cross-validation mean squared error by 9.41% relative to a GDP-lags-only model. These findings suggest modest predictive value for investment allocations while highlighting the limitations of model-based strategic recommendations.

### 实验/数据
未在摘要中明确给出。

### 结果
Temporal cross-validation and held-out evaluation show improved predictive losses relative to historical baselines, although directional classification remains weak (40% test accuracy).

### 结论/启示（面向电商发券、定价、营销算法等应用）
These findings suggest modest predictive value for investment allocations while highlighting the limitations of model-based strategic recommendations.

### 4. GeoCompass: A Camera-Aware Geometric VLM for Spatial Perception and Reasoning

- 作者：Yunshan Li, Runyi Yang, Qiaoyu Zhu, Zihao Yan, Zhongang Qi, Kanzhi Wu｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.13697v1

> 命中：hit_abstract=['CATE']

### 背景/问题
An image records a projection of a three-dimensional scene, so the apparent positions and sizes of objects depend jointly on scene structure and camera configuration. Viewing geometry therefore provides a common reference for reconstructing the scene and reasoning about its spatial relationships.

### 方法
We introduce GeoCompass, a camera-aware geometric vision-language model that makes this connection explicit by treating camera geometry as both an input modality and a prediction target. Joint geometric and language learning couples camera estimation with depth and three-dimensional scene structure, retaining geometric supervision as the model learns to answer spatial questions. GeoCompass achieves the highest RE-VSI average among the evaluated models below 7B and the highest MindCube score among the compared methods.

### 实验/数据
Experiments demonstrate improved geometric perception and spatial reasoning, with all public benchmark results obtained from RGB input alone. Our code, checkpoints, and data will be publicly available soon.

### 结果
Experiments demonstrate improved geometric perception and spatial reasoning, with all public benchmark results obtained from RGB input alone.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our code, checkpoints, and data will be publicly available soon.

### 5. When Early Offline Evaluation Rejects Better Conversion Models

- 作者：Zhe Dong｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.13650v1

> 命中：hit_abstract=['e-commerce']

### 背景/问题
Conversion-rate models are often compared offline on recent clicks whose conversions are still arriving. Such comparisons favor the model with lower average logits on the pending conversions.

### 方法
Conversion-rate models are often compared offline on recent clicks whose conversions are still arriving. Such comparisons favor the model with lower average logits on the pending conversions. Using only information available at each decision, a rule that declares a winner only when both corrections agree beyond a bias margin chose wrongly in 2.5% of Criteo comparisons with 7-day labels, and only between nearly tied models, against 25.0% for direct comparison.

### 实验/数据
Conversion-rate models are often compared offline on recent clicks whose conversions are still arriving. On Criteo data with 30-day labels, a network trained with a delayed-feedback loss had the lower mature log loss in all 8 development and holdout windows, yet a comparison one day after each window rejected it every time. Inverse probability of censoring weighting and label imputation remove most of this bias, but each fails under conditions found in real data, and their residual error matters more as traffic grows.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Delayed feedback thus changes how such models should be evaluated, not just trained.

### 6. Bayesian Positionwise Testing for Partial Rankings: Landslide or Photo Finish at the Ballon d'Or?

- 作者：Guanyu Hu, Xiao Wang｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.13615v1

> 命中：hit_abstract=['CATE']

### 背景/问题
The 2025 Ballon d'Or was decided by 321 points and the 2026 edition, under identical rules and jury size, by 28. Points tables cannot show whether the jury became divided or split only over the winner.

### 方法
We propose a Bayesian hierarchical generalized Mallows model that represents each ballot as stagewise deviations from an edition-specific consensus, so that agreement is measured by ballot position rather than by nominee and is comparable across editions. Applied to all 200 published ballots, the model shows that agreement over the winner fell by about 20 percentage points, changes at positions three to six were probably below ten points, and journalists backing different winners did not disagree more than expected about the rest of the ballot.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The 2026 photo finish reflects a dispute over the top of the ballot, not a divided jury.

### 7. EventPilot: Event Cameras for Dynamic Driving Reasoning and Planning

- 作者：Dongyue Lu, Guian Fang, Ao Liang, Wei Chow, Lingdong Kong, Camille Simon Chane, Wei Tsang Ooi｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.13599v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Driving decisions are governed by how agents and the ego vehicle move and how the scene evolves. Event cameras capture these dynamics with microsecond latency and high dynamic range, even at night and under glare, where frames degrade.

### 方法
Existing event-language data, however, focus on scene content and coarse motion categories, cover few scenes and adverse conditions, and derive their answers from RGB frames via language models, so their questions are biased toward frame-visible content and offer limited evidence on the role of events in motion reasoning and planning. We present EventPilot, a large-scale benchmark for dynamic driving reasoning and planning with events grounded solely in physical and geometric truth. Our model achieves state-of-the-art performance across all conditions over general, driving, and event-based VLMs.

### 实验/数据
Existing event-language data, however, focus on scene content and coarse motion categories, cover few scenes and adverse conditions, and derive their answers from RGB frames via language models, so their questions are biased toward frame-visible content and offer limited evidence on the role of events in motion reasoning and planning. Across eight real and simulated driving datasets, its 1.76M question-answer pairs over 21 types query metric motion, closing speed, time-to-collision, and future trajectories under matched clean, degraded, and real adverse frames.

### 结果
Our model achieves state-of-the-art performance across all conditions over general, driving, and event-based VLMs.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Compared against an identical RGB-only model, events yield substantial gains on degraded frames, real adverse scenes, and barely visible targets, while lowering open-loop planning error without ego status, showing that event streams recover both agent and ego dynamics where frames fail.

### 8. A Covariance Matrix Approach to the CONUS+ Run 2 CE$ν$NS Data: Standard Model Tests and New Physics Constraints

- 作者：M. Alpízar-Venegas, Alexis Aguilar-Arevalo｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.13585v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Phenomenological analyses of the CONUS+ run~2 measurement of coherent elastic neutrino-nucleus scattering (CE$ν$NS) are presented, using a Gaussian likelihood with a covariance matrix that includes statistical, normalization, quenching, energy calibration, and correlated background-shape uncertainties. With a reactor-on exposure four times larger than that of run~1 and reduced systematic uncertainties, the run~2 data yield more precise determinations and more stringent constraints for all the scenarios considered.

### 方法
The results obtained here are derived under the assumption of the Lindhard model as a working phenomenological description of the quenching effect in germanium.

### 实验/数据
With a reactor-on exposure four times larger than that of run~1 and reduced systematic uncertainties, the run~2 data yield more precise determinations and more stringent constraints for all the scenarios considered. The constraints on active-to-sterile oscillations also improve with respect to run 1, but remain not competitive with those of dedicated oscillation experiments.

### 结果
For light mediators, the CE$ν$NS limits improve over the full mass range, and including E$ν$ES strengthens the vector mediator limits by more than an order of magnitude at low masses. The constraints on active-to-sterile oscillations also improve with respect to run 1, but remain not competitive with those of dedicated oscillation experiments.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The results obtained here are derived under the assumption of the Lindhard model as a working phenomenological description of the quenching effect in germanium.

### 9. The View-Obstruction Problem for Spheres in Dimensions Eight Through Sixteen

- 作者：Vineet Kahlon｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.13569v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Place closed Euclidean balls of radius $r$ at every point of the shifted lattice $c + \mathbb{Z}^n$, where $c = (1/2, \dots, 1/2)$. The view-obstruction problem for spheres asks for the least $r$ such that every ray from the origin into the open positive orthant meets a ball; equivalently, it asks for $Δ_n = \sup_{v \in \mathbb{Z}_{>0}^n} \min_{t \in \mathbb{R}} \sum_{i=1}^n \|t v_i - 1/2\|^2$, where $\|x\|$ is the distance from $x$ to the nearest integer.

### 方法
Starting from the author's earlier determination of $Δ_6$ and $Δ_7$, we combine Tan and Zhang's primal Korkine-Zolotarev (KZ) projected-lattice framework with Allikvere's modular prime-divisibility and binary-lifting sieve to determine $Δ_n$ and prove uniqueness of the primitive attaining direction (up to coordinate permutation, with an explicit isolation gap of $10^{-6}$) for all nine dimensions $n = 8, \dots, 16$.

### 实验/数据
未在摘要中明确给出。

### 结果
Starting from the author's earlier determination of $Δ_6$ and $Δ_7$, we combine Tan and Zhang's primal Korkine-Zolotarev (KZ) projected-lattice framework with Allikvere's modular prime-divisibility and binary-lifting sieve to determine $Δ_n$ and prove uniqueness of the primitive attaining direction (up to coordinate permutation, with an explicit isolation gap of $10^{-6}$) for all nine dimensions $n = 8, \dots, 16$.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The method avoids enumerating vectors of bounded norm: exact rational Farkas certificates bound the covolume of every rational subspace of dimension at most three that could exceed the threshold, and a modular sieve over primes in exact integer arithmetic then excludes all such subspaces of dimension two and three and pins down the one-dimensional maximizer.

### 10. A Streaming Architecture for Quantum Error Syndrome Compression at 4 Kelvin

- 作者：Panagiotis Papanikolaou, Ryan Hou, Jennifer Volk, George Tzimpragos｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.13536v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Scaling quantum computers with more qubits increases the data volume transferred through cables between the millikelvin (mK) and room-temperature (300 K) domains. Advances in cryogenic qubit control aim to nearly eliminate 300 K-to-mK (downstream) communication, leaving mK-to-300 K (upstream) communication as a bandwidth bottleneck (periodic qubit measurement and data transfer for decoding are still needed).

### 方法
We propose IcePack, a streaming superconducting architecture for lossless quantum error syndrome compression.

### 实验/数据
Scaling quantum computers with more qubits increases the data volume transferred through cables between the millikelvin (mK) and room-temperature (300 K) domains. Advances in cryogenic qubit control aim to nearly eliminate 300 K-to-mK (downstream) communication, leaving mK-to-300 K (upstream) communication as a bandwidth bottleneck (periodic qubit measurement and data transfer for decoding are still needed). Our results demonstrate a 300x reduction in upstream data volume over digital readout without compression and 2.4-4x over emerging compression techniques.

### 结果
Scaling quantum computers with more qubits increases the data volume transferred through cables between the millikelvin (mK) and room-temperature (300 K) domains. This contributes to a Pareto improvement, cutting per-qubit upstream thermal load by 11x and latency by 10x, all while being compatible with existing decoders and available superconductor electronics processes.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Prototypes of the key system components were fabricated and experimentally validated.

### 11. Dynamic Edge Orientation in Iterated Logarithmic Time

- 作者：Gabriel Marques Domingues, David Erman, Minh Hang Nguyen, Shay Solomon｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13679v1

### 背景/问题
We study dynamic edge orientation in a graph on $n$ vertices that starts empty and undergoes a sequence of edge insertions and deletions while its arboricity stays at most $α$. The goal is to keep the out-degree of all vertices bounded while minimizing the update time.

### 方法
Since the 1999 work of Brodal and Fagerberg, two longstanding questions have been whether out-degree $O(α)$ can be maintained in $o(\log n)$ amortized update time even for constant arboricity, ideally in $O(1)$ time, and how closely worst-case guarantees can approach the amortized bounds. As our main result, building on the approach of Hiken and Wein, we show that for every integer $k\ge 1$, the Brodal-Fagerberg algorithm maintains out-degrees $C_kα$ and $C_kα\log^{(k+1)}n$ in amortized update times $C_k\log^{(k+1)}n$ and $C_k$, respectively, where $\log^{(k)}$ denotes the $k$-fold iterated logarithm and $C_k=2^{2^{O(k)}}$.

### 实验/数据
未在摘要中明确给出。

### 结果
In a recent breakthrough, Hiken and Wein showed that an out-degree of $O(α)$ can be maintained with $O(α\log\log n)$ amortized update time, which is an exponential improvement in the dependence on $n$ over the longstanding time barrier.

### 结论/启示（面向电商发券、定价、营销算法等应用）
We also show that the 2017 algorithm of Berglin and Brodal maintains out-degrees $O(C_kα+\log n)$ and $O(C_kα\log^{(k+1)}n\log n)$ in worst-case update times $O(\min\{C_kα,\log n\} +C_k\log^{(k+1)}n)$ and $O(C_k)$, respectively.

### 12. One Event, Many Interpretations: Dark Matter Scenarios for the LZ High Energy Nuclear Recoil

- 作者：Ayan Chattaraj, Anirban Majumdar, Dimitrios K. Papoulias, Rahul Srivastava｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13677v1

### 背景/问题
The LUX-ZEPLIN (LZ) Collaboration has recently reported a single high-energy nuclear recoil event, LZ230616, at $T_\mathcal{N}= 248 \pm 23 \rm{(stat)} \pm 23 \rm{(sys)}$ keV, with no accompanying excess at lower recoil energies. We interpret this event in terms of spin-1/2 dark matter (DM) scattering off xenon nuclei.

### 方法
Using a binned likelihood constructed from the public LZ data and the Feldman-Cousins approach, we determine the $90\%$ CL confidence regions and the local significance of each scenario. Finally, we examine tree-level inelastic scattering as well as loop-induced elastic scattering mediated by the Standard Model Higgs and $Z$ bosons, finding viable DM interpretations of the event.

### 实验/数据
Using a binned likelihood constructed from the public LZ data and the Feldman-Cousins approach, we determine the $90\%$ CL confidence regions and the local significance of each scenario. For the scalar and vector mediators, such an interpretation requires mass splittings of $|δ|\gtrsim 80$-$100$ keV, whereas for the spin-dependent interactions the data favor a DM interpretation across the entire kinematically accessible range of mass splittings considered.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Finally, we examine tree-level inelastic scattering as well as loop-induced elastic scattering mediated by the Standard Model Higgs and $Z$ bosons, finding viable DM interpretations of the event.

### 13. All Gates in the Two-Qutrit Dual-Unitary Hierarchy

- 作者：Mateo Cárdenes Wuttig, John Sous, Grace M. Sommers｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13676v1

### 背景/问题
Dual-unitary circuits, which remain unitary when space and time are exchanged, are exactly solvable minimal models of quantum chaos. A complete parametrization of their gates is only known for qubits, which lack the perfect two-site gates that maximally scramble local quantum information.

### 方法
Dual-unitary circuits, which remain unitary when space and time are exchanged, are exactly solvable minimal models of quantum chaos.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These parametrizations constrain the dynamics of the corresponding circuits: they determine sufficient conditions for mixing and bound how fast operators spread.

### 14. ORBIT: Online Robust Battery-Aware Scheduling for Collaborative VLM Inference over Solar-Powered LEO Satellite Networks

- 作者：Junfei Zhan, Hanlin Cai, Tengjiao He, Ozgur B. Akan｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13674v1

### 背景/问题
Future Low Earth Orbit (LEO) satellites will pro- cess imagery in orbit to deliver near-real-time analysis without downlinking raw data. Vision-language models (VLMs) provide broad visual recognition through large-scale image-text pretrain- ing, but their quality and resource costs vary across model scales.

### 方法
Vision-language models (VLMs) provide broad visual recognition through large-scale image-text pretrain- ing, but their quality and resource costs vary across model scales. We propose ORBIT (Online Robust Battery- Aware Inference Scheduling on Two Timescales), which combines hardware profiling with online Lyapunov scheduling. Profiling identifies a compact set of deployable configurations, while the per-slot scheduler controls task admission, model tier, and serving mode from the current system state.

### 实验/数据
Future Low Earth Orbit (LEO) satellites will pro- cess imagery in orbit to deliver near-real-time analysis without downlinking raw data. We propose ORBIT (Online Robust Battery- Aware Inference Scheduling on Two Timescales), which combines hardware profiling with online Lyapunov scheduling.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
On the four-satellite mainline, ORBIT sustains the 7B split with 2.0% downtime and satisfies the 5% service-level agreement (SLA).

### 15. A Decoder Exploiting Lift Structure in Binary Quantum LDPC Codes

- 作者：Yoji Uchiyama, Kenta Kasai｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13664v1

### 背景/问题
We propose a decoder that exploits the lift structure of binary quantum low-density parity-check (LDPC) codes to decode a measured binary syndrome. In a suitable basis, each sparse binary block in the second lift represents multiplication by a finite-field element.

### 方法
We propose a decoder that exploits the lift structure of binary quantum low-density parity-check (LDPC) codes to decode a measured binary syndrome. On the $[[1458,486,14]]$ code over a depolarizing channel with perfect syndrome measurements, the observed frame error rate at depolarizing probability $0.050$ was $4.07\times10^{-4}$ for the binary decoder and $1.07\times10^{-6}$ for the proposed decoder, about $1/380$ of the binary decoder's rate.

### 实验/数据
In a suitable basis, each sparse binary block in the second lift represents multiplication by a finite-field element.

### 结果
We propose a decoder that exploits the lift structure of binary quantum low-density parity-check (LDPC) codes to decode a measured binary syndrome. In a suitable basis, each sparse binary block in the second lift represents multiplication by a finite-field element.

### 结论/启示（面向电商发券、定价、营销算法等应用）
On the $[[1458,486,14]]$ code over a depolarizing channel with perfect syndrome measurements, the observed frame error rate at depolarizing probability $0.050$ was $4.07\times10^{-4}$ for the binary decoder and $1.07\times10^{-6}$ for the proposed decoder, about $1/380$ of the binary decoder's rate.

### 16. Sound tracks of government-released videos of unidentified anomalous phenomena reveal how the videos were recorded, copied, and processed

- 作者：Jacob Haqq-Misra, Ravi Kopparapu, Omer Eldadi, Celia Blanco, Alex Delacroix, Michael Shermer, Abraham Loeb｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13663v1

### 背景/问题
By November 2026 the U.S. Department of War's PURSUE program and the All-domain Anomaly Resolution Office (AARO) had released 186 video and audio records of unidentified anomalous phenomena (UAP), with little information about how each file was made.

### 方法
Audio forensics alone may not identify UAP but can check a released record's integrity.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Audio forensics alone may not identify UAP but can check a released record's integrity.

### 17. Why Does Deep Learning Generalize? Coherent Fitting

- 作者：Takuo Hamaguchi｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13660v1

### 背景/问题
Why do deep learning models memorize 100% random labels yet generalize on structured data? How do they avoid overfitting?

### 方法
Why do deep learning models memorize 100% random labels yet generalize on structured data? We find a ratchet mechanism in which Cancellation Tension forces models to progress from simple, shared features to finer ones ahead of memorization--whereas random labels offer no shared features and jump straight to memorization. To connect these stages to mild data assumptions that hold broadly in practice, we introduce two bridges between model and data: the Cross-Hessian and discrete holonomy.

### 实验/数据
Why do deep learning models memorize 100% random labels yet generalize on structured data? To connect these stages to mild data assumptions that hold broadly in practice, we introduce two bridges between model and data: the Cross-Hessian and discrete holonomy. Remarkably, this resolves the rethinking-generalization puzzle directly in the actual and practical setting of deep learning--without infinite-width limits, continuous-time or SDE approximations, full-batch assumptions, linear or squared-loss surrogates, or synthetic data generators--and the algebraic, variational, and discrete-dynamical core of all main theorems is machine-checked in Lean 4.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Remarkably, this resolves the rethinking-generalization puzzle directly in the actual and practical setting of deep learning--without infinite-width limits, continuous-time or SDE approximations, full-batch assumptions, linear or squared-loss surrogates, or synthetic data generators--and the algebraic, variational, and discrete-dynamical core of all main theorems is machine-checked in Lean 4.

### 18. A general discussion on the relation between divergences in the dynamical Casimir effect and the discontinuities in the velocity and acceleration of the mirror

- 作者：Odemar Julião do N. Neto, Maxwell F. de Araújo, Stanley S. Coelho, Danilo T. Alves｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13659v1

### 背景/问题
Considering a real massless scalar field in a two-dimensional spacetime, Moore [J. Math.

### 方法
未在摘要中明确给出。

### 实验/数据
Considering a real massless scalar field in a two-dimensional spacetime, Moore [J. In this way, Moore showed that even by considering that the field in the cavity initially has a finite energy equal to the static Casimir energy, its subsequent energy can diverge once one of the mirrors begins to move.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
In this way, our results generalize the corresponding discussions found in the literature.

### 19. A standardized schema for automated meta-analysis of white-matter tracts literature

- 作者：Stephen Kiilu, Kimberly L. Ray, Austin J. Leigh, Franco Pestilli｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13658v1

### 背景/问题
Coordinated communication between cortical regions relies on white matter (WM) structural connectivity, which makes up half of human brain volume and is vital for understanding development, aging, and disease. Advances in diffusion MRI (dMRI) and tractography allow in vivo mapping of major WM tracts across individuals.

### 方法
To address this, we developed a schema-based, LLM-driven WM extraction framework featuring a harmonized tract vocabulary derived from atlases, pipelines (e.g., TractSeg), and biomedical ontologies (Uberon, SNOMED CT). Evaluated on a manually annotated dataset of PubMed articles on dementia, our framework significantly improved tract extraction F1 scores by up to 18% across four of five LLMs (all q < 0.001).

### 实验/数据
Evaluated on a manually annotated dataset of PubMed articles on dementia, our framework significantly improved tract extraction F1 scores by up to 18% across four of five LLMs (all q < 0.001).

### 结果
Evaluated on a manually annotated dataset of PubMed articles on dementia, our framework significantly improved tract extraction F1 scores by up to 18% across four of five LLMs (all q < 0.001).

### 结论/启示（面向电商发券、定价、营销算法等应用）
This demonstrates that vocabulary-guided LLM extraction can scale WM research synthesis, advancing large-scale meta-analysis.

### 20. Multitask, Every Region, All at Once: Region-Conditioned Simulation-Based Inference with Signal Detection and Region Evaluation at Colliders

- 作者：Yong Sheng Koay, Thorsten Glüsenkamp, Stefano Moretti, Prashant Singh｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13657v1

### 背景/问题
Collider simulations jointly encode whether an event is signal or background, the physics parameters governing signal events, and the kinematics used to define the signal regions. Standard pipelines with machine learning treat these as separate problems: training a classifier for signal detection, performing simulation-based inference for parameter estimation within a fixed region, and separately optimizing the region itself, despite all three coming from the same simulation and statistics.

### 方法
We introduce a region-aware framework that conditions a shared backbone on the signal region definition, so that signal detection, parameter inference, and region ranking come from a single model. This is amortized over both candidate regions and candidate parameters, so a single trained model serves any in-distribution candidate region without retraining. We test the approach on an idealized Gaussian bump-hunt, and on a more realistic non-resonant mono-jet dark matter search at the Large Hadron Collider.

### 实验/数据
Collider simulations jointly encode whether an event is signal or background, the physics parameters governing signal events, and the kinematics used to define the signal regions. Standard pipelines with machine learning treat these as separate problems: training a classifier for signal detection, performing simulation-based inference for parameter estimation within a fixed region, and separately optimizing the region itself, despite all three coming from the same simulation and statistics. Its backbone also provides a starting point that can be adapted to a chosen region by fine-tuning with far less data than training from scratch.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results thus motivate a unified learning approach with collider simulations as we head towards building a foundation model for collider analysis in the near future.

### 21. All's Fair that Ends Fair? Reconfiguring Proportional Committees with Ordinal Preferences

- 作者：Chris Dong, Jannik Peters｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13647v1

### 背景/问题
We study the proportional multiwinner voting problem with ordinal preferences from the perspective of combinatorial reconfiguration. Given two committees, we say that these are connected within a proportionality notion if, starting from one committee, we can swap out single candidates until we arrive at the other while maintaining proportionality at each step.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Finally, we consider the notion of local-stability and obtain similar results compared to the rank-based notions: while we cannot always connect two locally stable committees while maintaining local stability, we can guarantee connection by allowing the interim committees to satisfy a parameterized version of local stability.

### 22. Polynomial Equivalence of DRAT and Deletion Substitution Redundancy Without New Variables

- 作者：Shu Chi｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13640v1

### 背景/问题
Clausal proof systems without new variables capture what SAT solvers can certify on the input alphabet. Buss and Thapen (2021) showed that, with clause deletion, DRAT$^-$, DSPR$^-$ and DPR$^-$ are polynomially equivalent, and singled out the relative strength of DPR$^-$ and deletion substitution redundancy (DSR$^-$) as an open question.

### 方法
未在摘要中明确给出。

### 实验/数据
A substitution step for a clause $C$ is simulated in place: after one Davis-Putnam elimination, a variable of $C$ acts as a switch, the substituted clauses are renamed on the branch where $C$ is false, and the database is restored exactly.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The main results are formally verified in Lean 4.

### 23. Safe Deployment-Time Learning from Untrusted Users

- 作者：Derda Kaymak, Bing Liu｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13633v1

### 背景/问题
An agent learning after deployment must get labels for novel classes from users. A practical pipeline, which we call DTL, checks each label against a vision-language model (VLM) and the agent's classifier, and asks a large language model (LLM) whether a new word is a synonym of a known one.

### 方法
A practical pipeline, which we call DTL, checks each label against a vision-language model (VLM) and the agent's classifier, and asks a large language model (LLM) whether a new word is a synonym of a known one. We propose SafeDTL, where the agent's visual evidence decides: the learner consents before a label joins a known class, an LLM synonym verdict stays a proposal until images under both names look alike, and repeatedly refuted claims are removed.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Across four benchmarks, SafeDTL holds the first attack to at most 2.2% and camouflaged false labels to at most 26.2% (DTL: 95.0-100.0%), changing clean accuracy by -1.1 to +2.0 points.

### 24. Engineering Markov Blankets for Clinical Triage: Triadic Active Inference Analysis of Interactive Scheduling Artifacts

- 作者：Cumhur Erkut, Daniel Zielasko｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13629v1

### 背景/问题
Interactive decision-support systems in safety-critical domains such as Emergency Department (ED) triage are usually evaluated through aggregate throughput metrics. In this paper, we formulate a general computational interaction model for auditing interactive scheduling artifacts as an asymmetric triadic Active Inference system.

### 方法
In this paper, we formulate a general computational interaction model for auditing interactive scheduling artifacts as an asymmetric triadic Active Inference system. We couple a Designer (policy architect), an Artifact (triage scheduling interface), and Users (four parallel clinician archetypes) under the DAU framework across interlocked Markov blankets. Grounded in active inference, our framework formalizes interface calibration as sensory likelihood precision and quantifies mutual predictability via the bidirectional Synchronization Index (SI), Variational Free Energy (VFE), and Expected Free Energy (EFE) decomposed into epistemic and pragmatic components.

### 实验/数据
未在摘要中明确给出。

### 结果
On the other hand, the weakest increases equity distress by a factor of three, and doubles cognitive overload.

### 结论/启示（面向电商发券、定价、营销算法等应用）
A systematic blanket-noise sweep demonstrates a generalizable, monotonic relationship between interface likelihood noise, synchronization collapse, and operator precision rigidity.

### 25. Coarse Lodato Proximities

- 作者：Ivy Dey, Arthur Hawkins, Mitchell Loh, Jeremy Siegert｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13624v1

### 背景/问题
In this paper we introduce a coarse (large scale) analog of the extant Lodato proximities. We show that all coarse structures induce coarse Lodato proximities, which stands in contrast to the somewhat surprising fact that coarse structures do not always induce coarse proximities.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
This work further fills in the landscape of structures in general coarse geometry as well as further describes the duality (or lack thereof) between uniform geometry and coarse geometry.

### 26. SimNet++: From Real Captures to Physically Interactive Worlds

- 作者：Quan Meng, Snehal Jauhri, Angela Dai｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13621v1

### 背景/问题
Real scenes capture how people use space through small objects, movable parts, and cluttered arrangements shaped by their interactions. Reconstructing these scenes requires recovering the detailed geometry as well as physical structure reflecting these complex arrangements in these real observations.

### 方法
未在摘要中明确给出。

### 实验/数据
We introduce SimNet++, a dataset reconstructed from all 1006 ScanNet++ scenes as physically interactive twins, with instance, part, articulation, material, and physical property annotations.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
To produce physically interactive reconstructions, we use observation-grounded physical refinement, combining visual, geometric, and physical checks to guide reconstruction at both object and scene levels, addressing penetration, instability, and articulation motion.

### 27. Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2

- 作者：Umair Mehmood Imam｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13614v1

### 背景/问题
We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party benchmark, in its 13 European languages, Heimdal leaves 7.9% of personal-data characters visible, against 12.9% for GLiNER2 and 16.0% for OpenAI privacy-filter, and it is the lowest of all six models we tested in every one of the 13 languages.

### 方法
We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party benchmark, in its 13 European languages, Heimdal leaves 7.9% of personal-data characters visible, against 12.9% for GLiNER2 and 16.0% for OpenAI privacy-filter, and it is the lowest of all six models we tested in every one of the 13 languages.

### 实验/数据
We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party benchmark, in its 13 European languages, Heimdal leaves 7.9% of personal-data characters visible, against 12.9% for GLiNER2 and 16.0% for OpenAI privacy-filter, and it is the lowest of all six models we tested in every one of the 13 languages.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We describe a fair evaluation protocol, report paired confidence intervals, and show where Heimdal still loses.

### 28. Anomalous Low-Energy Thermal Transport in the 1/9 Magnetization Plateau of a Kagome Antiferromagnet

- 作者：Suguru Hosoi, Andrew AbdelMalak, Jui-Lin Chin, Minseong Lee, Eun Sang Choi, Filip Ronning, Shota Suetsugu, Zhengyang Liao 等｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13609v1

### 背景/问题
The recently discovered 1/9 magnetization plateau in the kagome antiferromagnet YCu$_3$(OH)$_{6.5}$Br$_{2.5}$ represents a new regime of frustrated quantum magnetism whose microscopic nature remains largely unexplored. Here we report thermal-transport measurements within the lower portion of the 1/9 plateau (14--18 T).

### 方法
未在摘要中明确给出。

### 实验/数据
Below the plateau onset, the longitudinal thermal conductivity $κ_{xx}$ decreases with field, consistent with enhanced spin-phonon scattering. This field evolution occurs while the magnetization remains nearly fixed at 1/9 of the saturation value. The contrast between an incompressible magnetization plateau and the temperature-field evolution of the thermal conductivity suggests that low-energy degrees of freedom within the plateau influence thermal transport.

### 结果
In contrast, within the plateau, $κ_{xx}$ increases continuously from 14 to 18 T at intermediate temperatures.

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results establish anomalous thermal transport within the measured portion of the 1/9 plateau and motivate microscopic theories of its low-energy dynamics.

### 29. An Efficient FFT--Woodbury Shifted Interface Method for Robin Interfaces on Unfitted Cartesian Grids

- 作者：Cheng-Hau Yang, Mark C. Messner, Tianchen Hu｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13600v1

### 背景/问题
Voxel-based fast Fourier transform (FFT) methods enable efficient simulations of complex microstructures on structured grids, but conventional formulations cannot readily accommodate discontinuous interface jumps requiring independent one-sided traces. We address this limitation through an FFT-accelerated finite-volume Shifted Interface Method (FFT-Woodbury SIM) for scalar conduction problems on unfitted Cartesian grids.

### 方法
未在摘要中明确给出。

### 实验/数据
Voxel-based fast Fourier transform (FFT) methods enable efficient simulations of complex microstructures on structured grids, but conventional formulations cannot readily accommodate discontinuous interface jumps requiring independent one-sided traces. To preserve second-order local flux accuracy under interface shifting, a two-stage, one-sided quadratic patch recovery reconstructs independent field traces and true-normal fluxes at the physical interface, combines them into a weighted shared Robin flux, and transfers the resulting one-sided fluxes to Cartesian surrogate facets through a flux-constrained fit.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Across all 2D and 3D benchmarks considered, FFT-Woodbury SIM achieves smaller errors or reference-relative discrepancies at lower serial assembly-plus-solve cost than the tested IFM discretizations.

### 30. Linear Stability in the Finite-Dimensional $P_λ$ Problem near $λ=1$

- 作者：Beata Deregowska, Barbara Lewandowska｜年份：2026｜发布时间：2026-12-08｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.13590v1

### 背景/问题
Let $V$ be an $n$-dimensional real Banach space with absolute projection constant at most $1+\varepsilon$, where $0\leq\varepsilon<1/21$. We show that $$ d(V,\ell_\infty^n)\leq 1+\frac{22\varepsilon}{1-21\varepsilon}.

### 方法
The linear order is optimal, since $d(V,\ell_\infty^n)-1\geqλ(V)-1$ and $λ(V)$ can approach one from above even in dimension two.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our counterexamples can be chosen arbitrarily close to Euclidean space in each dimension $n\geq3$.
