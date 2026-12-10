# CausalRadar 日报 - 2026-12-10

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. Would Firms Adopt LLM Pricing Agents? Algorithm-Choice Equilibria, Punishment Tests and Finite-Horizon Play

- 作者：Martin Bichler, Philip Hierhager, Kassian Köck, Fabian Pieroth｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**15.50**
- 链接：https://arxiv.org/abs/2612.15329v1

> 命中：hit_scenario=['discount', 'pricing']；hit_title=['pricing']；hit_abstract=['CATE', 'pricing']

### 背景/问题
Large language model (LLM) agents are entering algorithmic pricing. We study specific LLM deployments, each defined by a model, an objective prompt and a market-history format, in repeated Bertrand duopolies with homogeneous goods, and ask three game-theoretic questions.

### 方法
Large language model (LLM) agents are entering algorithmic pricing. We study specific LLM deployments, each defined by a model, an objective prompt and a market-history format, in repeated Bertrand duopolies with homogeneous goods, and ask three game-theoretic questions. Told that the rival is the same model, they hold the monopoly price through the last period in 57 of 60 runs; we show that, against a rival expected at the monopoly price, this is a best reply only under beliefs in which the rival's price depends on one's own, such as near-certain mirroring.

### 实验/数据
Forced price cuts from identical logged states reveal a one-period matching response that deters a cut only for discount factors of at least 0.9; agents reading summaries of the same data do not respond.

### 结果
Replacing a standard method by Gemini reading period-by-period histories (GR) raises profit significantly only if the replaced method is a rule-based repricer.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Told that the rival is the same model, they hold the monopoly price through the last period in 57 of 60 runs; we show that, against a rival expected at the monopoly price, this is a best reply only under beliefs in which the rival's price depends on one's own, such as near-certain mirroring.

### 2. From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail

- 作者：Sourish Dey｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**11.50**
- 链接：https://arxiv.org/abs/2612.15411v1

> 命中：hit_scenario=['promotion', 'recommendation']；hit_abstract=['causal inference', 'promotion']

### 背景/问题
Large language model (LLM) agents are increasingly used as natural-language interfaces to business data, but the analytics they call are usually predictive rather than interventional. Business questions such as "which lever should I pull, and by how much?" cannot be answered reliably from historical correlations: a promotion timed around a holiday can look more effective than it really was.

### 方法
Large language model (LLM) agents are increasingly used as natural-language interfaces to business data, but the analytics they call are usually predictive rather than interventional. We present a framework that couples causal inference with a conversational agent, so a non-technical user can ask such questions in plain language and receive an answer grounded in estimated cause and effect. The framework's checks behave largely as intended, separating a genuine effect from a spurious one only where the evidence supports it.

### 实验/数据
Large language model (LLM) agents are increasingly used as natural-language interfaces to business data, but the analytics they call are usually predictive rather than interventional. On a large public retail dataset, two markdown levers each show a significant average effect, but neither survives further testing: one fails a fixed-effects check, and the other is not corroborated by an independent backdoor estimator.

### 结果
On a large public retail dataset, two markdown levers each show a significant average effect, but neither survives further testing: one fails a fixed-effects check, and the other is not corroborated by an independent backdoor estimator.

### 结论/启示（面向电商发券、定价、营销算法等应用）
This applied contribution offers a reproducible template for moving from descriptive dashboards toward responsible conversational decision support.

### 3. Six Pitfalls in Measuring the Cost of Coding Agents: Evidence from a Cross-provider Study of Code Mode

- 作者：Max Reischl, Alexander Feurer｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**9.50**
- 链接：https://arxiv.org/abs/2612.15434v1

> 命中：hit_scenario=['pricing', 'ads']；hit_abstract=['pricing']

### 背景/问题
Agent benchmarks now report dollars beside accuracy, but cost is usually estimated from token counts and one provider's price list, on one task suite, in one run and one execution order. We compared code mode (programmatic tool calling) against native tool calling across six models from five providers, plus four other open-source harnesses, on two task suites (8,520 planned cells), under a pre-registered protocol.

### 方法
We compared code mode (programmatic tool calling) against native tool calling across six models from five providers, plus four other open-source harnesses, on two task suites (8,520 planned cells), under a pre-registered protocol. (1) Token volume is not cost: pricing tokens without cache accounting reverses the sign of the code-mode effect for three of six models. (5) Cost without quality misleads: on one model code mode looked 54% dearer per task but was 101% dearer per solved task, because it solved fewer tasks (46 vs 60 of 62).

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We give a checklist for cost measurement and release the gateway, logs and analysis code.

### 4. Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use

- 作者：Xvyuan Liu, Honglin Zhang, Zhiheng Zheng, Zhaolu Wang, Zhuohang Li, Jingbo Xu, Yuwei Du, Jianjie Fang 等｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**7.00**
- 链接：https://arxiv.org/abs/2612.15470v1

> 命中：hit_scenario=['ads']；hit_abstract=['CATE']

### 背景/问题
Turning generalist vision-language models into native robot-use agents via online reinforcement learning promises to unify reasoning and physical control without demonstrations or bespoke action heads. Yet existing end-to-end RL pipelines concatenate every past frame and thought into one growing transcript, spending 33k H100 GPU-hours on LIBERO while hitting 256k context limits, whereas distillation pipelines rely on closed-source teachers and external 3D tools that sacrifice native reasoning.

### 方法
Turning generalist vision-language models into native robot-use agents via online reinforcement learning promises to unify reasoning and physical control without demonstrations or bespoke action heads. We present Phycoder, a physical coding model trained directly from binary simulation rewards via SPARK, our efficient robot-use RL framework. Trained from the Qwen3.8-27B base model across all 40 LIBERO tasks from Step 0, Phycoder surpasses PEAR at 75.0% versus 74.4% in 3.1k H100 GPU-hours, using over 10x less compute, 6.8x fewer interaction rounds, and zero context overflow.

### 实验/数据
Turning generalist vision-language models into native robot-use agents via online reinforcement learning promises to unify reasoning and physical control without demonstrations or bespoke action heads. We present Phycoder, a physical coding model trained directly from binary simulation rewards via SPARK, our efficient robot-use RL framework.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
It further reaches 72.5% zero-shot on LIBERO-Plus, leading PEAR by 10.3 percentage points overall and doubling initial-state robustness to 80.0%.

### 5. A Bregman Proximal Point Method with Bound Identification for Linearly Constrained Optimal Transport

- 作者：Di Hou, Tianyun Tang, Kim-Chuan Toh｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**7.00**
- 链接：https://arxiv.org/abs/2612.15463v1

> 命中：hit_scenario=['pricing']；hit_abstract=['pricing']

### 背景/问题
We propose a Bregman proximal point method with bound identification, called BIPPA, for discrete linearly constrained optimal transport. Its tailored bounded entropy kernel keeps the entries of the transport matrix within their bounds and the slack variables of the inequality side constraints positive through its domain without introducing additional dual variables.

### 方法
We propose a Bregman proximal point method with bound identification, called BIPPA, for discrete linearly constrained optimal transport.

### 实验/数据
In our experiments on eleven test problems from four classes, BIPPA achieves substantial computational savings over state-of-the-art solvers on CPU and GPU platforms and solves instances with approximately 268 million variables to a relative KKT residual of $10^{-8}$ in less than two minutes on a single NVIDIA GeForce RTX 3090 GPU.

### 结果
In our experiments on eleven test problems from four classes, BIPPA achieves substantial computational savings over state-of-the-art solvers on CPU and GPU platforms and solves instances with approximately 268 million variables to a relative KKT residual of $10^{-8}$ in less than two minutes on a single NVIDIA GeForce RTX 3090 GPU.

### 结论/启示（面向电商发券、定价、营销算法等应用）
In our experiments on eleven test problems from four classes, BIPPA achieves substantial computational savings over state-of-the-art solvers on CPU and GPU platforms and solves instances with approximately 268 million variables to a relative KKT residual of $10^{-8}$ in less than two minutes on a single NVIDIA GeForce RTX 3090 GPU.

### 6. Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast

- 作者：Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang, Jiaye Wu, Jun Myeong Choi, Rushikesh Zawar, Roni Sengupta, Xue Bai｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.15464v1

> 命中：hit_scenario=['ads']

### 背景/问题
Character image animation aims to animate a character in a still image using the motion from a reference video, and existing methods are designed to reproduce this motion faithfully. However, creators often need to modify specific motion attributes in real-world videos, such as the direction of movement or the pose of a limb, while preserving the rest of the motion.

### 方法
We present EditAnimate, a method that follows the reference video while making edits specified by a text instruction. We find that naively fine-tuning video generative models on pairs of videos with and without the requested edits leads to a failure we call the reference shortcut: the model tends to copy the reference motion and ignore the instruction. It occurs because the image and the reference video determine most of the target video, allowing the model to achieve a low training loss without following the instruction.

### 实验/数据
未在摘要中明确给出。

### 结果
On in-the-wild videos, it makes the requested edits while preserving the remaining reference motion better than all compared methods, including commercial systems.

### 结论/启示（面向电商发券、定价、营销算法等应用）
On in-the-wild videos, it makes the requested edits while preserving the remaining reference motion better than all compared methods, including commercial systems.

### 7. AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim

- 作者：Congrong Xu, Siyuan Bian, Jun Gao｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.15487v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Frontier coding agents such as GPT-6 Astra can now write a whole room as a Blender program, which makes them a promising route to real-to-sim (Real2Sim) reconstruction from a photo or a video. These agents work in a feedback-refinement loop: they render the scene, compare it with the input and edit the scene program.

### 方法
We present AHa-3D, a harness that brings 3D vision into the agentic loop as tools and leaves the judgments to the agent.

### 实验/数据
未在摘要中明确给出。

### 结果
AHa-3D lowers the Chamfer Distance of the best prior method on HARMONY300 by 20% and its photometric loss by half, outperforms all the baselines on two video benchmarks, and builds complete rooms from in-the-wild RGB videos.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The project page is at https://kevinxu02.github.io/real2sim-indoor-site/aha3d/.

### 8. Cybersecurity Resilience and Inclusive Growth in Women-Led SMEs: The Roles of AI Adoption and Digital Social Innovation

- 作者：Tahereh Hasani｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.15436v1

> 命中：hit_abstract=['causal inference']

### 背景/问题
This study examines how women-led small and medium-sized enterprises (SMEs) translate digital investments into inclusive firm performance, focusing on cybersecurity resilience and the moderating roles of institutional support and digital culture. Drawing on dynamic capabilities theory, the study proposes a moderated-mediation framework linking artificial intelligence (AI) adoption and digital social innovation (DSI) to inclusive growth.

### 方法
Drawing on dynamic capabilities theory, the study proposes a moderated-mediation framework linking artificial intelligence (AI) adoption and digital social innovation (DSI) to inclusive growth. The analysis uses 158 survey responses from owners or co-owners of Canadian women-led SMEs in digitally intensive sectors and reports covariance-based structural equation modeling (CB-SEM) and interaction analyses. However, inconsistent model-fit statistics and incomplete reporting of indirect effects and interaction models constrain interpretation.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The study conceptualizes cybersecurity resilience as a value-enabling organizational capability and provides preliminary empirical insights into the conditions under which digital transformation may support inclusive firm performance.

### 9. Strong photon-magnon coupling with enhanced participation ratio of spiral resonators

- 作者：Tarang Singh, Saurabh Kushwaha, Rakesh Kumar Nayak, Biswanath Bhoi, Rajeev Singh｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.15418v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Hybrid systems with photon-magnon coupling (PMC) are promising platforms for coherent information processing. While strong PMC has been widely demonstrated, the role of the participation ratio of the resonator elements, in setting the coupling strength is yet to be fully understood in multi-element systems.

### 方法
the share of rf mode field carried by the ESRR, varies non-monotonically, peaking at $N=7$ and decreasing as the ESRR approaches the EDSRR's inner ring. These results identify the participation ratio of the rf field, as a quantitative design metric for the coupling strength of multi-element planar resonators at room temperature.

### 实验/数据
The experiments show an anticrossing for $N>1$, with the coupling strength and cooperativity ($C$) peaking for $N=7$ and falling at $N=9$; strong coupling ($g>κ,γ_m$ (photon and magnon losses)) holds for $N\geq7$. The field at the YIG hardly varies with $N$ (filling factor $η\approx5$-6% for all $N$ except $η\approx2$% for $N=5$), whereas the participation ratio, i.e. the share of rf mode field carried by the ESRR, varies non-monotonically, peaking at $N=7$ and decreasing as the ESRR approaches the EDSRR's inner ring.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results identify the participation ratio of the rf field, as a quantitative design metric for the coupling strength of multi-element planar resonators at room temperature.

### 10. Strong edge coloring of bipartite graphs with restricted Ore-degree

- 作者：Eshal Adnan, Runze Wang｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15484v1

### 背景/问题
In a strong edge coloring, any two edges that are incident or joined by a third edge receive distinct colors. The Ore-degree of a graph is the maximum sum of the degrees of the endpoints of an edge.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We also prove the conjecture for all $S_{1,1,3}$-free bipartite graphs and show that the bound is sharp.

### 11. How squeezing shapes the relations between heat, spin, and photocurrents in open quantum systems

- 作者：Debopriyo Ghosh, Devvrat Tiwari, Subhashish Banerjee｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15480v1

### 背景/问题
Heat and spin currents are central to quantum thermodynamics and transport, but they are expectation values of the system state, not what an experiment records. A detector monitoring the environment instead records quanta, whose statistics are given by full counting statistics (FCS).

### 方法
In all models the heat current into a qubit is half its frequency times its spin current, unless a drive stores energy.

### 实验/数据
Heat and spin currents are central to quantum thermodynamics and transport, but they are expectation values of the system state, not what an experiment records.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For a spin-boson bath with memory, heat and spin currents stay proportional, but a negative decay rate prevents a standard photocurrent.

### 12. Comparison of Lazard ring and diagonal of algebraic cobordism

- 作者：Xuyang Chen, Honghui Ding｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15456v1

### 背景/问题
Assuming the projective resolution of singularities and of pairs announced in December 2026, we prove the Claborn--Fossum vanishing $$ \operatorname{CH}^j(\operatorname{Spec} R)=0\qquad(j>0) $$ for excellent regular local rings $R$ with $F$-finite residue fields at all points of positive characteristic, including regular local rings essentially of finite type over $\mathbb{Z}$. We also prove Voevodsky's conjecture that for every regular local ring $R$ the canonical map from the Lazard ring to the geometric diagonal of algebraic cobordism is an isomorphism $$ L_*\xrightarrow{\ \sim\ }\bigoplus_{n\in\mathbb{Z}}π_{2n,n}(\mathrm{MGL}_R).

### 方法
未在摘要中明确给出。

### 实验/数据
Assuming the projective resolution of singularities and of pairs announced in December 2026, we prove the Claborn--Fossum vanishing $$ \operatorname{CH}^j(\operatorname{Spec} R)=0\qquad(j>0) $$ for excellent regular local rings $R$ with $F$-finite residue fields at all points of positive characteristic, including regular local rings essentially of finite type over $\mathbb{Z}$.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
$$

### 13. Chiral tuning of the Tavis-Cummings model to protect geometric phases against dissipation

- 作者：Ali Martin Zynda, Fernando C. Lombardo, Paula I. Villar｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15454v1

### 背景/问题
The geometric phase of an open quantum system is usually fragile, since the environment tends to make it drift away from its unitary value. In the Jaynes-Cummings model, however, it has been observed that this does not happen when the atom and the cavity are on resonance, and the structural reason for it has remained unclear.

### 方法
In the Jaynes-Cummings model, however, it has been observed that this does not happen when the atom and the cavity are on resonance, and the structural reason for it has remained unclear.

### 实验/数据
In this work we look for that reason in a more general setting, with many identical emitters coupled to a cavity with a Kerr nonlinearity and interacting with each other through Ising and dipole-dipole terms. We confirm this with full master-equation simulations and work out the case of two emitters in detail, where it also becomes clear that the protection is lost for initial states outside the family.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We confirm this with full master-equation simulations and work out the case of two emitters in detail, where it also becomes clear that the protection is lost for initial states outside the family.

### 14. VoltEDA: Nonlinear Electrodermal Activity Decomposition Using Volterra-Laguerre Modeling

- 作者：Youngsun Kong, Yongbin Lee, I-Ping Chen, Ki H. Chon｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15453v1

### 背景/问题
Common decomposition methods for electrodermal activity (EDA), which reflects sympathetic sudomotor activity, assume linear driver-response dynamics. We developed VoltEDA, a Volterra-Laguerre framework modeling nonlinear interactions among delayed sudomotor inputs.

### 方法
We developed VoltEDA, a Volterra-Laguerre framework modeling nonlinear interactions among delayed sudomotor inputs. The nonlinear third-order model achieved significantly higher median driver F1 (0.68) than the linear first-order model and all benchmarks (up to 0.49). Nonlinear second- and third-order models showed favorable driver sparsity compared with the linear first-order model and most benchmarks.

### 实验/数据
We developed VoltEDA, a Volterra-Laguerre framework modeling nonlinear interactions among delayed sudomotor inputs. We compared VoltEDA with seven benchmarks using synthetic recordings, experimental heat-pain data (87 participants), and clinical dental-pain data (103 participants). In clean simulations, VoltEDA achieved significantly lower phasic errors than all benchmarks and lower tonic errors than most.

### 结果
In clean simulations, VoltEDA achieved significantly lower phasic errors than all benchmarks and lower tonic errors than most. The nonlinear third-order model achieved significantly higher median driver F1 (0.68) than the linear first-order model and all benchmarks (up to 0.49). Across pain datasets, VoltEDA captured significantly greater increases in phasic activity relative to prestimulus baseline than several benchmarks, particularly during stronger stimulation, suggesting improved isolation of stimulus-evoked responses.

### 结论/启示（面向电商发券、定价、营销算法等应用）
These findings suggest nonlinear modeling improves EDA decomposition, supporting affective state assessment and physiological monitoring.

### 15. Unconditional quantum advantage at the Razborov-Smolensky frontier

- 作者：Libor Caha, Xavier Coiteux-Roy｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15452v1

### 背景/问题
Constant-depth quantum circuits can solve relation problems that their classical counterparts provably cannot solve. Until now, the strongest complexity-theoretic separation for $QNC^0$-circuits was against $AC^0$, the class of constant-depth, polynomial-size classical circuits composed of unbounded fan-in AND and OR gates, as well as NOT gates.

### 方法
The validity of a proposed solution can nevertheless be checked in $AC^0[p]$. Since no lower bounds comparable to those of Razborov-Smolensky are known for even slightly stronger models such as $AC^0[6]$, extending this unconditional quantum advantage to such models will require a breakthrough in classical circuit complexity.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Since no lower bounds comparable to those of Razborov-Smolensky are known for even slightly stronger models such as $AC^0[6]$, extending this unconditional quantum advantage to such models will require a breakthrough in classical circuit complexity.

### 16. Akcoglu's maximal ergodic theorem on non-commutative $L_p$-spaces

- 作者：Hiranmoy Ghorui, Guixiang Hong, Samya Kumar Ray｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15450v1

### 背景/问题
Let $1<p<\infty$, and let $(\calM,τ)$ be a semifinite von Neumann algebra equipped with a normal faithful semifinite trace $τ$. Let $T:L_p(\calM)\to L_p(\calM)$ be a positive contraction on the associated non-commutative $L_p$-space.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our argument avoids the use of dilation, which is unavailable for general positive contractions in the non-commutative setting, and yields a completely new proof of Akcoglu's maximal ergodic theorem even in the classical setting.

### 17. Time-Domain Similarity Search on a Reconfigurable CAM with Latch-Based Top-1 and Fixed-Radius Selection

- 作者：Md Mizanur Rahaman Nayan, Azad J Naeemi｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15449v1

### 背景/问题
Similarity search includes pairwise distance computation followed by top candidate selection, is critical in any classification tasks spanning classical machine learning to advanced large language model. In this work, we present an energy efficient, fast and scalable time-domain similarity search engine with three contributions.

### 方法
Similarity search includes pairwise distance computation followed by top candidate selection, is critical in any classification tasks spanning classical machine learning to advanced large language model. In this work, we present an energy efficient, fast and scalable time-domain similarity search engine with three contributions.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Implemented in TSMC 28nm, we achieves 2.1 ns latency and 0.51 pJ/search, with 7.4x lower energy and 17.4x smaller area than Winner-Takes-All (WTA) tree baseline at matched accuracy of 92% on CIFAR-10.

### 18. Pretraining Generalizable Optimizers for Constrained Multi-Objective Optimization

- 作者：Weibo Gao, Xingyu Wu, Kay Chen Tan｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15448v1

### 背景/问题
Pretrained optimizers have shown promise in learning reusable search strategies across black-box optimization problems. However, existing pretrained optimizers primarily address unconstrained problems, while learning-based approaches to constrained multi-objective optimization problems (CMOPs) remain largely limited to specific search mechanisms.

### 方法
However, existing pretrained optimizers primarily address unconstrained problems, while learning-based approaches to constrained multi-objective optimization problems (CMOPs) remain largely limited to specific search mechanisms. To address this challenge, we propose \textbf{UniCMO}, a pretrained \textbf{Uni}fied \textbf{C}onstrained \textbf{M}ulti-Objective \textbf{O}ptimizer that learns to generate candidate populations conditioned on current and historical search states. Experiments demonstrate the generalization and dimensional scalability of UniCMO, with a single model surpassing the strongest teacher in seven of eight hypervolume ratio comparisons and achieving the highest aggregate ratios across all evaluated dimensionalities in out-of-distribution settings.

### 实验/数据
Experiments demonstrate the generalization and dimensional scalability of UniCMO, with a single model surpassing the strongest teacher in seven of eight hypervolume ratio comparisons and achieving the highest aggregate ratios across all evaluated dimensionalities in out-of-distribution settings.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Experiments demonstrate the generalization and dimensional scalability of UniCMO, with a single model surpassing the strongest teacher in seven of eight hypervolume ratio comparisons and achieving the highest aggregate ratios across all evaluated dimensionalities in out-of-distribution settings.

### 19. MAICoS: A toolkit for the Molecular Analysis of Interfacial and Confined Systems

- 作者：Henrik Stooß, Philip Loche, Adyant Agrawal, Maximilian R. Becker, Kira Fischer, Simon Gravelle, Philipp Stärk, Alexander Schlaich｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15435v1

### 背景/问题
We present MAICoS (Molecular Analysis for Interfacial and Confined Systems), an open-source Python library for analyzing molecular simulations of interfacial and confined systems. Built on MDAnalysis, MAICoS computes density, velocity, orientation, and dielectric profiles in planar, cylindrical, and spherical geometry as well as planar and cylindrical pair distribution functions.

### 方法
We present MAICoS (Molecular Analysis for Interfacial and Confined Systems), an open-source Python library for analyzing molecular simulations of interfacial and confined systems. Since all geometries are treated within the same framework, interfacial quantities of different systems become quantitatively comparable. Besides presenting MAICoS itself, we show how the performed analyses can serve as input for effective models relevant for coarse-graining and analytical theories.

### 实验/数据
We present MAICoS (Molecular Analysis for Interfacial and Confined Systems), an open-source Python library for analyzing molecular simulations of interfacial and confined systems. For the droplet, the Laplace compression of the water core yields an interfacial tension of $49\,\mathrm{mN\,m^{-1}}$, close to the experimental value, and the electrostatic interfacial potential of $-0.35\,$V agrees with that of the planar water-hexane interface.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Besides presenting MAICoS itself, we show how the performed analyses can serve as input for effective models relevant for coarse-graining and analytical theories.

### 20. When English Says Only "You": Script and Social Register in LLM Generation

- 作者：Madhu Sudhan Rao Beesetty, Surbhi Sharma, Deepa Batlahalli Shivanna｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15419v1

### 背景/问题
Does requesting Latin-script romanization change the address register an LLM chooses when translating English "you"? We test eight models from five vendors on seven languages, with 242 message frames in three social contexts.

### 方法
We test eight models from five vendors on seven languages, with 242 message frames in three social contexts. Urdu moves like Hindi; Russian loses sensitivity, mostly through one or two models.

### 实验/数据
未在摘要中明确给出。

### 结果
Judge-derived sensitivity does not detectably decrease in Telugu or Kannada (Telugu is exploratory), and increases in Hindi under both LLM judges.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Partial post-review human analyses do not replace submitted results: Telugu agreement is below the registered gate, pooled judge-human kappa gaps exceed 0.10 at point estimate for Hindi and Telugu (each informative pooled interval includes 0.10; Kannada's are zero-width), and paired human-label delta is not estimable.

### 21. Extended Learning Self-Tuning Regulator: Learning What Repeats and Robust to Changes

- 作者：Homayoon Beigi｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15412v1

### 背景/问题
Robots repeat their tasks, but the trip, payload, friction, or tempo changes between repetitions. The Learning Self-Tuning Regulator (LSTR) of Li, Beigi, et al.

### 方法
(1990, 1993), tested then on a piezoelectric actuator, learns a local model of the robot at every sampling instant across the repetitions. With its model held over a trip, a change of the plant reaches its position error only through its prediction error.

### 实验/数据
未在摘要中明确给出。

### 结果
There the ELSTR alone tracked significantly better than the strongest classical iterative learning control (ILC) in 48 and worse in 4, all on the muscle joint. Over the 70, the ELSTR+ref tracked significantly better than the ELSTR alone in 41 and worse in 6. On the robots a later joint commissioning of the base did as well or better without learning.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The ELSTR alone lost under 2% there.

### 22. M2-brane $S^3/\mathbb Z_k$ instantons in mass deformed ABJM

- 作者：Zihan Wang｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15410v1

### 背景/问题
We study Euclidean M2-brane instantons wrapping $S^3/\mathbb Z_k$ in the deformed eleven-dimensional background dual to ABJM theory with a one-parameter mass deformation. The deformation lifts the zero modes that were present in the undeformed background.

### 方法
For the remaining mixed world-sheet instanton sector, we propose possible M2-brane embeddings.

### 实验/数据
未在摘要中明确给出。

### 结果
The deformation lifts the zero modes that were present in the undeformed background.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The bosonic-, fermionic-, and mixed-vertex contributions to the free energy cancel for all values of $\varkappa$, which provides further evidence in support of the M2-ensemble proposal where the instanton contribution is conjectured to be one-loop exact.

### 23. Screened massive expansion of Yang-Mills theory in first-order form

- 作者：S. Martins-Filho, G. Krein｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15406v1

### 背景/问题
Yang-Mills theory has long served as a laboratory for exploring gravity. In its first-order formulation, this analogy becomes particularly structural: in both theories, the introduction of an auxiliary field reduces all self-interactions to a single momentum-independent cubic vertex.

### 方法
Here, we consider Yang-Mills theory, whose infrared behavior is known from lattice simulations, to test in this formulation the screened massive expansion, a nonperturbative approach that uses only perturbative tools.

### 实验/数据
In its first-order formulation, this analogy becomes particularly structural: in both theories, the introduction of an auxiliary field reduces all self-interactions to a single momentum-independent cubic vertex. Here, we consider Yang-Mills theory, whose infrared behavior is known from lattice simulations, to test in this formulation the screened massive expansion, a nonperturbative approach that uses only perturbative tools. First, we show that renormalizing the gauge field, the ghosts and the coupling as in the second-order theory makes all Green's functions of the gauge field finite to all orders, while the auxiliary field needs no renormalization.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Although the mass parameter $m$ differs considerably between the first- and second-order formulations, the gauge-independent poles of the gluon propagator remain close.

### 24. Gaussian and Brownian limits in real-analytic dynamics of zero topological entropy

- 作者：Matthew J. Colbrook, George Stepaniants｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15404v1

### 背景/问题
We construct a real-analytic flow on a closed five-dimensional manifold. The flow and its time-$1/m$ maps, $m=1,2,\ldots$, have zero topological entropy and preserve a common analytic volume form of mass one.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Varying the interval exchange gives infinitely many growth exponents for the integral of the form along the base flow.

### 25. SwitchXL-Think - Pick Any Language of Thought: A Cold-Start Recipe for Switchable Reasoning Languages in LLMs

- 作者：Luis Vasquez-Reina｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15396v1

### 背景/问题
Chain-of-thought (CoT) reasoning in large language models is overwhelmingly produced in English, regardless of the user's language, leaving non-English speakers unable to follow or audit the model's thinking. We present, to the best of our knowledge, the first recipe that yields a cold-start model in which the reasoning language is a per-request controllable parameter at inference time.

### 方法
Chain-of-thought (CoT) reasoning in large language models is overwhelmingly produced in English, regardless of the user's language, leaving non-English speakers unable to follow or audit the model's thinking. We present, to the best of our knowledge, the first recipe that yields a cold-start model in which the reasoning language is a per-request controllable parameter at inference time.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Following current literature, we position this SFT as a format-instilling cold-start whose task-accuracy cost should be recoverable with multilingual RL.

### 26. Coding Agents Can Hide and Restore Facts in Model Weights

- 作者：Avinash Goutham Aluguvelly｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15395v1

### 背景/问题
Coding agents can now edit a language model's weights directly. We show that one such agent can hide facts in a small fine-tuned model without any gradient training, and that a second agent, given only the edited weights, can usually restore them.

### 方法
Coding agents can now edit a language model's weights directly. We show that one such agent can hide facts in a small fine-tuned model without any gradient training, and that a second agent, given only the edited weights, can usually restore them. The first agent makes a model (Qwen, Llama or Gemma, about 1B parameters) stop answering ten of the hundred invented facts it was trained on, using a limited budget of forward passes to check its work.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
An audit by a capable agent that recovers nothing does not show that the facts were removed, and should be reported as a failure to recover.

### 27. The signature of the crossing matrix controls the chaos-integrability transition in multi-species double-scaled SYK

- 作者：Hao Dai, Yu-Ge Chen, Li-Guo Qin, Li-Jun Tian｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15385v1

### 背景/问题
For symmetric crossing matrices with positive couplings, the chaos-integrability transition of double-scaled SYK chords is constrained by the signature of $M$. The saddle equations follow from a convex functional exactly when $M$ is positive semidefinite, so all-ones, symmetric rank-one and semidefinite block-diagonal $M$ are trivial; a transition requires a negative eigenvalue, though the indefinite cone exceeds the wedge.

### 方法
The other sign: one negative coupling removes the saddle above a critical length, two exponentials give an $O(β)$ tower, and the non-Hermitian all-ones model is protected by the collapse, its saddle becoming complex only above the fold.

### 实验/数据
It is a two-field fold: for $M=[[1,s],[s,s^2x]]$ it exists only in a window of $x$ ending at $x_*=0.2155\pm0.002$ ($βJ=50$), where the jump vanishes as $\sqrt{x_*-x}$, and ends at $s_c=0.559$ in the length direction.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
New physics requires new crossings, not new species.

### 28. Weil divisors and accumulating jumping numbers

- 作者：Christopher Hacon, Stefano Urbinati｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15378v1

### 背景/问题
In this paper we construct two examples of pathological behaviour of non $\mathbb Q$-Cartier Weil divisors. In the first example, we construct a Gorenstein log canonical threefold $X$ and a numerically Cartier, Weil divisor $D$ such that there does not exist an ample Cartier divisor $A$ for which $\mathcal O _X(m(D+A))$ is generated for all integers $m>0$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Both constructions use the Poincaré bundle on a product of elliptic curves.

### 29. SpectroBench: Can Vision-Language Models Read and Draw Voice?

- 作者：Jie Chu, Ying Wen, Muning Wen｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15377v1

### 背景/问题
Vision-language models, or VLMs, now do far more than describe images. They draw pictures and are starting to generate video.

### 方法
Vision-language models, or VLMs, now do far more than describe images. For example, given ten options, the four strongest models we test pick the word spoken by a real person 64% to 76% of the time. However, a 2025 study found VLMs close to random guessing even with four options, which shows how fast these models are improving.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
To the best of our knowledge, this is the first work to show that general-purpose VLMs can both read sound content from spectrograms and draw spectrograms that become intelligible speech and music.

### 30. QC-optimal reversible circuits for $n \geq 4$ use at most one maximal Toffoli gate

- 作者：Krzysztof Podlaski, Kamil Szczepanik｜年份：2026｜发布时间：2026-12-09｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.15372v1

### 背景/问题
Reversible circuits are a basic building block of low-energy computing and of quantum computation, and their quality is commonly measured by the quantum cost (QC). On $n$ lines the most expensive gate of the usual libraries is the maximal Toffoli gate, with $n-1$ control lines.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Consequently, an exact synthesis algorithm may discard every candidate circuit with two maximal gates.
