# CausalRadar 日报 - 2026-12-29

- 新增条目数：**30**
- 数据源：arXiv / Semantic Scholar /（可选）Google Scholar

## 运行备注
- 未设置 SERPAPI_KEY：已跳过 Google Scholar（建议使用 SerpAPI 以保证稳定）。

## 今日新增（按相关度排序）

### 1. Hüsler--Reiss meet Black--Scholes

- 作者：Ilya Molchanov, Michael Schmutz｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**12.00**
- 链接：https://arxiv.org/abs/2612.44673v1

> 命中：hit_scenario=['discount', 'pricing', 'ads']；hit_abstract=['pricing']

### 背景/问题
A Hüsler--Reiss distribution is uniquely determined within its family by its bivariate margins. We ask whether these margins also determine the joint distribution among all max-stable distributions with the same univariate margins.

### 方法
For two assets, the prices of individual calls and exchange options at all strikes determine the joint distribution at maturity under the pricing measure if they agree with those of a one-factor Black--Scholes model. In contrast, if the Gaussian log returns in the reference model have a nonsingular covariance matrix, the same option prices do not even determine the price of a call on the maximum of the two assets.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We also derive sharp bounds on stable tail dependence functions in terms of extremal coefficients and discuss their interpretation in statistical decision theory.

### 2. Go-MLLM-Bench: Perception, Decisions, and State Updates in $19\times 19$ Go

- 作者：Jiaqing Xie, Ziheng Chi, Shifan Zhao｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**7.00**
- 链接：https://arxiv.org/abs/2612.44651v1

> 命中：hit_scenario=['ads']；hit_abstract=['CATE']

### 背景/问题
Multimodal models are increasingly expected to act on what they see, but reading a scene, choosing an action from it and updating it after the action are different skills that one success rate mixes together. We introduce Go-MLLM-Bench, which pairs images, exact board matrices and move histories for 300 positions from distinct games of $19\times 19$ Go.

### 方法
Multimodal models are increasingly expected to act on what they see, but reading a scene, choosing an action from it and updating it after the action are different skills that one success rate mixes together. On six tracking games, a fine-tuned model reads 65 of 66 images exactly but makes no exact updates in 60 attempts, even with the true previous board and a decoder that enforces valid output. Handing the update to a rule engine, starting from the model's own reading, recovers every state.

### 实验/数据
未在摘要中明确给出。

### 结果
Across three seeds, joint supervision improves board reconstruction without a consistent gain in move agreement over a token-matched control.

### 结论/启示（面向电商发券、定价、营销算法等应用）
These findings show why benchmarks should score reading, decisions and updates separately.

### 3. Inference limits tacit collusion among language-model sellers in a uniform-price auction

- 作者：Nunzio Lore, Dmitry Kharlapenko｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**7.00**
- 链接：https://arxiv.org/abs/2612.44627v1

> 命中：hit_scenario=['pricing']；hit_abstract=['pricing']

### 背景/问题
Firms delegate pricing and bidding to algorithms, and competition authorities ask whether such algorithms can collude without an agreement. Large language models (LLMs) are candidate bidding agents.

### 方法
Large language models (LLMs) are candidate bidding agents. Instructed to maximise their own profit, all four models withhold supply in a duopoly (position 0.34 to 0.89). With three sellers, three models bid the equilibrium, and with five sellers all four do.

### 实验/数据
Nine experimental stages yield 19 items in three subgroups: intent to collude, strategic sophistication and monitor quality.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
In these markets the inference of hidden conduct limits tacit collusion.

### 4. Blue-Decide-2B: A Single-Pass Decision Model for Multi-Question Warehouse CCTV Monitoring

- 作者：Sahil Chachra, Akash James, Shubham Baid, Sreyas K, Aakash Asim Roy, Kunal Kislay, Nishant Sinha｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**7.00**
- 链接：https://arxiv.org/abs/2612.44581v1

> 命中：hit_scenario=['ads']；hit_abstract=['CATE']

### 背景/问题
Warehouse video monitoring can be cast as a fixed checklist of yes/no questions asked about every short event: is anyone standing on cargo, is a box being thrown, is a pallet jack in use. Small vision-language models (VLMs) are usually fine-tuned to answer such checklists as generated text.

### 方法
Small vision-language models (VLMs) are usually fine-tuned to answer such checklists as generated text. We build Blue-Decide-2B, a single-pass decision model on Qwen3.5-2B, a hybrid Gated DeltaNet/attention VLM: it reads an event's frames and up to ten questions once, and a pointer head returns one probability per question without generating text. We compare it with a generative fine-tune of the same backbone, both served in FP8 by vLLM, on the validation set used for model selection and on 120 held-out events (515 human-verified judgements, 37 new question wordings), with three training seeds for the decision model.

### 实验/数据
For checklist monitoring, deciding is a cheaper way to reach the accuracy we measured for generation, not a more accurate one, and validation gains should be confirmed on held-out data with several seeds.

### 结果
On validation the decision model looks clearly better: it catches 162 vs 136 of 211 positives at 24 false alarms, with an area under the ROC curve (AUROC) of 0.937 vs 0.905.

### 结论/启示（面向电商发券、定价、营销算法等应用）
For checklist monitoring, deciding is a cheaper way to reach the accuracy we measured for generation, not a more accurate one, and validation gains should be confirmed on held-out data with several seeds.

### 5. Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM Training

- 作者：Yan Bai, Lingrui Mei, Simiao Zhang｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**7.00**
- 链接：https://arxiv.org/abs/2612.44577v1

> 命中：hit_scenario=['ads']；hit_abstract=['CATE']

### 背景/问题
In reinforcement learning for language models, a sampler and a trainer can agree on the probability of every token in a response yet produce different policy gradients. We show how this discrepancy arises when the same output gradient propagates through different intermediate states.

### 方法
In reinforcement learning for language models, a sampler and a trainer can agree on the probability of every token in a response yet produce different policy gradients. On a 30B-parameter model, evenly spacing four interior anchors rather than clustering them reduces mean policy-gradient error relative to dense replay sixfold, from 10.78% to 1.79%, at identical loss and communication cost.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Spacing gives more faithful gradients, yet clustering leads at this checkpoint.

### 6. HapCap: Correcting the Haptic Knowledge of a Vision-Language Model with a Few Human Haptic Attribute Ratings

- 作者：Michikuni Eguchi, Yuichi Hiroi, Norihisa Miki, Takefumi Hiraki｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**5.00**
- 链接：https://arxiv.org/abs/2612.44630v1

> 命中：hit_scenario=['ads']

### 背景/问题
For robots to handle everyday objects as people expect, they need to know how people rate properties of those objects such as hardness and roughness. Human haptic attribute estimation provides this knowledge by predicting human ratings on haptic adjectives from an object's image and haptic signals.

### 方法
We present HapCap, a human haptic attribute estimator built on large-scale pretrained models. A frozen time-series foundation model encodes the haptic signals, and a Vision-Language Model (VLM) reads the result together with the object image.

### 实验/数据
However, prior estimators learn how objects feel only from one of the few small rating datasets; their knowledge therefore stays largely confined to that dataset. We evaluate HapCap on 52 everyday objects from PHAC-2, a public dataset in which a robot touched each object and multiple people rated it on a set of haptic adjectives. On all four metrics, HapCap agrees with these ratings more closely than prior estimators trained only on the rating dataset (e.g., a mean absolute error of 0.42 vs.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The code will be made publicly available upon acceptance.

### 7. The discrete homotopy hypothesis fails for undirected graphs

- 作者：Sergei O. Ivanov, Xiaomeng Xu｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.44664v1

> 命中：hit_abstract=['CATE']

### 背景/问题
The discrete homotopy hypothesis asserts that the cubical nerve functor $N:\mathsf{Gra}_\infty\to\mathsf{Spc}$ is an equivalence of $\infty$-categories, where $\mathsf{Gra}_\infty$ is the $\infty$-categorical localization of the category of undirected graphs at cubical weak equivalences and $\mathsf{Spc}$ is the $\infty$-category of spaces. We construct a sequence of finite CW complexes $X_i$ and essential maps $α_i:X_i\to S^2\vee S^2$ such that, for every graph $G$ and every map $f:S^2\vee S^2\to NG$, the composite $f\circα_i$ is nullhomotopic for all sufficiently large $i$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We also exhibit an interior cover of a finite Čech closure space for which cubical excision fails and construct a span of finite graphs that has no pushout in $\mathsf{Gra}_\infty$.

### 8. GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents

- 作者：Jianlei Chang, Weiyu Guo, Xiangyu Xu｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.44628v1

> 命中：hit_abstract=['CATE']

### 背景/问题
Robot-use agents (RUAs) leverage the reasoning and coding capabilities of vision-language models to perform robotic manipulation through closed-loop interactions. While online reinforcement learning (RL) has shown promise in improving RUAs, low learning efficiency and limited generalization remain key challenges.

### 方法
Robot-use agents (RUAs) leverage the reasoning and coding capabilities of vision-language models to perform robotic manipulation through closed-loop interactions. Compared with Fast-RUA under the same model initialization and number of RL updates, GoodRUA increases the proportion of informative rollout groups from 17.9% to 51.0%, achieving a 3.37$\times$ speedup in rollout collection and a 2.42$\times$ speedup in overall online training.

### 实验/数据
While online reinforcement learning (RL) has shown promise in improving RUAs, low learning efficiency and limited generalization remain key challenges. Compared with Fast-RUA under the same model initialization and number of RL updates, GoodRUA increases the proportion of informative rollout groups from 17.9% to 51.0%, achieving a 3.37$\times$ speedup in rollout collection and a 2.42$\times$ speedup in overall online training.

### 结果
We further incorporate group-consistent visual augmentation to improve generalization. Compared with Fast-RUA under the same model initialization and number of RL updates, GoodRUA increases the proportion of informative rollout groups from 17.9% to 51.0%, achieving a 3.37$\times$ speedup in rollout collection and a 2.42$\times$ speedup in overall online training. Meanwhile, GoodRUA achieves success rates of 98.50%, 88.12%, and 86.79% on LIBERO, LIBERO-PRO, and LIBERO-Plus, outperforming Fast-RUA by 6.50, 3.75, and 2.86 percentage points, respectively, while reaching 92% on LIBERO 5.0$\times$ faster.

### 结论/启示（面向电商发券、定价、营销算法等应用）
We hope that GoodRUA and our empirical findings will provide a strong foundation for future research on robot-use agents.

### 9. Four Candidates Suffice in Small Electorates: Condorcet Winning Sets with Few Rankings or Few Voters

- 作者：Daniel Karabekyan, Alexander Karpov｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**4.50**
- 链接：https://arxiv.org/abs/2612.44599v1

> 命中：hit_abstract=['CATE']

### 背景/问题
For every election with at most 104 equally weighted voters, there is a committee of at most four candidates such that no strict majority prefers any one outsider to all its members. The number of candidates is unrestricted.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Exact rational certificates verify the finite inequalities in the proof.

### 10. From Dynamical Casimir Effect to Analogue Hawking Radiation in a Superconducting Circuit

- 作者：Vladimir Toussaint｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44026v1

### 背景/问题
We show that a superconducting coplanar waveguide (CPW) terminated by a flux-tunable SQUID --- the same platform used in dynamical Casimir experiments --- can realise analogue Hawking radiation when driven with a monotonic Fermi--Dirac velocity ramp $\dot L(t) = v_f/(1+e^{-t/τ_s})$, with $τ_s$ the characteristic timescale of the velocity switch-on and $v_f$ the final velocity. We derive the exact Bogoliubov transformation for all three kinematic regimes --- subluminal ($α\equiv v_f/v<1$), luminal ($α=1$), and superluminal ($α>1$), where $v$ is the CPW phase velocity.

### 方法
未在摘要中明确给出。

### 实验/数据
We show that a superconducting coplanar waveguide (CPW) terminated by a flux-tunable SQUID --- the same platform used in dynamical Casimir experiments --- can realise analogue Hawking radiation when driven with a monotonic Fermi--Dirac velocity ramp $\dot L(t) = v_f/(1+e^{-t/τ_s})$, with $τ_s$ the characteristic timescale of the velocity switch-on and $v_f$ the final velocity. For experimentally accessible parameters ($L_{\min}=1.2\,\mathrm{mm}$, $τ_s=20\,\mathrm{ps}$) in the luminal regime, the Hawking

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
For experimentally accessible parameters ($L_{\min}=1.2\,\mathrm{mm}$, $τ_s=20\,\mathrm{ps}$) in the luminal regime, the Hawking

### 11. List Decoding of Hyperderivative Reed--Solomon Codes up to the Singleton Bound

- 作者：Huiyue Lei, Haojie Gu, Jun Zhang｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44683v1

### 背景/问题
A hyperderivative Reed--Solomon code records the first $s$ Taylor coefficients of a polynomial of degree less than $t$ at each of $r$ distinct points over a field of size $q$ and characteristic $p$. In the Niederreiter--Rosenbloom--Tsfasman metric, each column contributes its correct prefix length to the agreement.

### 方法
未在摘要中明确给出。

### 实验/数据
A hyperderivative Reed--Solomon code records the first $s$ Taylor coefficients of a polynomial of degree less than $t$ at each of $r$ distinct points over a field of size $q$ and characteristic $p$.

### 结果
For $s\ge S$, the bit complexity improves to $n^{O(κ/\varepsilon)}\operatorname{poly}(\log q)$.

### 结论/启示（面向电商发券、定价、营销算法等应用）
We construct decoding balls containing $Θ_κ(\varepsilon^{-κ})$ messages at rates tending to zero, showing that the exponent $κ$ is sharp.

### 12. Revealing Contextuality of Classically Simulable States and Its Connection to Nonlocality

- 作者：Sumit Mukherjee, Archan S. Majumder｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44680v1

### 背景/问题
Can classically simulable quantum statistics conceal contextuality that would otherwise be revealed through access to additional degrees of freedom? We answer this question affirmatively by introducing the notion of \emph{extended contextuality} for quantum preparations, investigating its contextuality in higher-dimensional realizations involving pure states and ideal measurements.

### 方法
Using this framework, we prove that every pairwise nonorthogonal ensemble of weakly antidistinguishable quantum states exhibits extended contextuality. We further construct ensembles whose states approach one another and the maximally mixed state with increasing dimension, while retaining extended contextuality.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Our results thus reveal a fundamental distinction between the classical simulability of operational statistics and the contextuality of their underlying quantum realizations.

### 13. Reduced DM-RS Overhead in 6G NTNs with EP2D Channel Prediction

- 作者：Bruno De Filippo, Carla Amatetti, Alessandro Vanelli-Coralli｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44678v1

### 背景/问题
Sixth-generation (6G) non-terrestrial networks promise ubiquitous coverage but operate under link-budget-limited spectral efficiency. Channel prediction emerges as a key technique to reduce pilot overhead at the 6G air interface, allowing the transmission of pilot-free slots by tracking slot-wise channel variations through artificial intelligence algorithms.

### 方法
This paper proposes an encoder-predictor-dual-decoder (EP2D) neural architecture that jointly refines the current-slot channel estimate and predicts the next slot's channel frequency response through a modular weight-tied backbone. These gains persist when the pre-trained model is evaluated under mismatched fading and mobility conditions, and ablation studies confirm the role of loop unrolling and weight tying in the performance gain of the proposed models. All three EP2D variants achieve an inference cost and parameter count under 40k multiply and accumulate operations per physical resource block and 2k parameters, respectively, and target the 1 ms slot-duration inference latency constraint on representative low-power accelerators, indicating that the proposed architecture is compatible with on-board satellite deployment.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
All three EP2D variants achieve an inference cost and parameter count under 40k multiply and accumulate operations per physical resource block and 2k parameters, respectively, and target the 1 ms slot-duration inference latency constraint on representative low-power accelerators, indicating that the proposed architecture is compatible with on-board satellite deployment.

### 14. Maximizing the First Positive Steklov Eigenvalue of Trees with a Fixed Number of Leaves and Bounded Degree

- 作者：Jing Huang, Shuchao Li｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44675v1

### 背景/问题
Let $T$ be a finite tree whose boundary is the set of leaves, and let $λ_2(T)$ be its first positive Steklov eigenvalue. For integers $\ell,D\ge3$, let $\T(\ell,D)$ be the family of trees with $\ell$ leaves and maximum degree at most $D$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
We also prove that $ \left|λ(\ell,D)-\frac{D(D-2)}{(D-1)\ell}\right| <(7-2\sqrt6)\frac{D^2}{\ell^2}.$ The constant is optimal even as $\ell/D\to\infty$, and the order $\ell^{-2}$ is sharp for each fixed $D$.

### 15. Noise-Robust N-way K-shot Acoustic Event Classification with Multi-Condition Support Set and Shot Repetition

- 作者：Julian Miguel von Aspern, Bruno Defraene, Anastasios Vafeiadis, Tim Fingscheidt｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44666v1

### 背景/问题
In few-shot learning, including N-way K-shot classification, there is limited research regarding acoustic event classification under realistic background noise conditions. In this paper, we propose two shot augmentation techniques towards noise-robust few-shot classification, along with a framework and a useful measure to quantify the performance of classification systems on N-way K-shot classification tasks under various noisy conditions.

### 方法
In this paper, we propose two shot augmentation techniques towards noise-robust few-shot classification, along with a framework and a useful measure to quantify the performance of classification systems on N-way K-shot classification tasks under various noisy conditions. Second, we present a shot repetition strategy to further increase noise variance in the support set, without needing more clean shots.

### 实验/数据
We extensively evaluate SNR sampling strategies using six N-way K-shot classification systems and perform ablations, including two signal datasets, noise domain mismatch (cross-noise) experiments, and shot repetition ablations on the strongest system. We find that one sampling strategy is consistently at or near the best for all six systems and both signal datasets within our evaluated SNR range.

### 结果
Second, we present a shot repetition strategy to further increase noise variance in the support set, without needing more clean shots. Further, we demonstrate that using shot repetition in addition to SNR sampling can yield better performance while simultaneously requiring even fewer unique shots than just using SNR sampling.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Further, we demonstrate that using shot repetition in addition to SNR sampling can yield better performance while simultaneously requiring even fewer unique shots than just using SNR sampling.

### 16. Physics-Guided Machine Learning for Grid-Scale Prediction of Indian Summer Monsoon Rainfall

- 作者：Naimish Mani B, James A. Baskaradas, Akhilesh Raja｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44662v1

### 背景/问题
Seasonal forecasts of Indian summer monsoon rainfall (ISMR) are usually issued for spatial averages, which can hide regional variability that matters for agriculture and water management. We test how well machine-learning models predict June-September (JJAS) rainfall at each of 4,964 0.25 degree cells of India Meteorological Department (IMD) gridded data from information available on 15 May: pre-monsoon ERA5 fields, 22 climate indices and MERRA-2 surface aerosol.

### 方法
We test how well machine-learning models predict June-September (JJAS) rainfall at each of 4,964 0.25 degree cells of India Meteorological Department (IMD) gridded data from information available on 15 May: pre-monsoon ERA5 fields, 22 climate indices and MERRA-2 surface aerosol. Various model configurations, from linear regression to vision transformers, are evaluated by leave-one-year-out cross-validation over 1980-2025 with every preprocessing step fitted inside the training fold, and 2026 is forecast retrospectively as an independent test year.

### 实验/数据
We test how well machine-learning models predict June-September (JJAS) rainfall at each of 4,964 0.25 degree cells of India Meteorological Department (IMD) gridded data from information available on 15 May: pre-monsoon ERA5 fields, 22 climate indices and MERRA-2 surface aerosol.

### 结果
A physics-guided loss term that penalises errors in the area-weighted regional total increases the all-India MSSS of a convolutional network from +0.06 to +0.17 (pre-specified one-sided test, p=0.035).

### 结论/启示（面向电商发券、定价、营销算法等应用）
The largest errors occur in years when El Nino develops after May and in years dominated by intraseasonal break spells.

### 17. The singular braid group is linear

- 作者：Hatice Çay, Mohamad N. Nasser｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44659v1

### 背景/问题
For a representation $ρ$ of the braid group $B_n$, we study the $Φ$-type extension of $ρ$ to the singular braid group $SB$, given by $τ_i\longmapsto aρ(σ_i)+bρ(σ_i)^{-1}+cI$ for $1\le i\le n-1$. First, for an indeterminate $a$, we show that the $Φ$-type extension of the Burau representation to $SB_n$ with parameters $(1-a,0,a)$ is faithful if and only if the Burau representation of $B_n$ itself is faithful, that is, if and only if $n\le 4$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Hence $SB$ is linear for all $n\ge 2$.

### 18. Temporal Rank Restoration for Blind Estimation of Frequency Offsets in Partly Calibrated Arrays

- 作者：Jialang Li, Lutao Liu, Muran Guo｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44655v1

### 背景/问题
In partly calibrated arrays, frequency mismatches among subarray receivers can impair coherent direction finding even when sampling is synchronized. A constant frequency offset introduces a linear phase drift common to all sources at a subarray, whereas a subarray displacement introduces a source-dependent static phase shift.

### 方法
We propose temporal rank restoration (TRR) for blind estimation of the relative receiver frequency offsets. The proposed approach exploits the fact that frequency compensation preserves the singular values of each subarray data matrix but can change the rank of the stacked noiseless observations.

### 实验/数据
The proposed approach exploits the fact that frequency compensation preserves the singular values of each subarray data matrix but can change the rank of the stacked noiseless observations. For $K$ sources, TRR estimates the offsets by fitting a common $K$-dimensional temporal subspace to the compensated data without prior knowledge of the array manifold or the source waveforms.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Numerical results show that, for long records at moderate to high signal-to-noise ratios, the mean squared error of the offset estimates is close to the conditional Cramér-Rao bound.

### 19. HeLEOsat: Estimating Surface Solar Irradiance from Low-Earth Orbit Satellite Observations

- 作者：Lot E. van Neerbos, Max Aragon, Jose Gomez, Quentin Paletta, Peter Naylor, Johannes Happich, Angela Meyer, Martin van Gijzen｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44654v1

### 背景/问题
Surface solar irradiance is currently measured by pyranometers at single points, estimated from geostationary satellites on kilometre-scale grids, or mapped locally from all-sky imagers whose maps are calibrated and validated against point measurements only. Decametre-scale shortwave radiation maps derived from Low-Earth orbit (LEO) satellite imagery could fill this gap by providing a spatially resolved reference for super-resolving geostationary products and enhancing irradiance maps from all-sky camera networks.

### 方法
We present HeLEOsat, to our knowledge the first method to derive surface solar irradiance maps from LEO imagery that resolve individual clouds and their shadows at decametre scale, and evaluate its Sentinel-2 implementation on a 10 m grid.

### 实验/数据
未在摘要中明确给出。

### 结果
Against 2082 native-pixel observations from the dense PyrNet pyranometer network at Lindenberg, Germany, HeLEOsat gives RMSE 191.4 W m$^{-2}$ and correlation 0.81, better than CAMS (259.2 W m$^{-2}$, 0.68), but a median within-scene correlation of only 0.36. Cloud-height and variability diagnostics attribute this to shadow placement, sampling mismatch, and missing three-dimensional radiative effects, which define the priorities for improvement.

### 结论/启示（面向电商发券、定价、营销算法等应用）
Cloud-height and variability diagnostics attribute this to shadow placement, sampling mismatch, and missing three-dimensional radiative effects, which define the priorities for improvement.

### 20. FLARE: Flight Length and Reward Estimation from LLM Preferences in Drone Swarms

- 作者：Hadi Fares, Ammar Mohanna｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44648v1

### 背景/问题
We study preference learning for teams of seven simulated drones. Under neutral instructions, a language model chose the longer flight in 55.9% of 143 comparisons with step counts hidden and 93.7% on the same pairs with counts shown.

### 方法
Under neutral instructions, a language model chose the longer flight in 55.9% of 143 comparisons with step counts hidden and 93.7% on the same pairs with counts shown.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
On Escort, the learned reward reduced drift at the wider setting, but all 20 gated policies had higher tracking error than a stationary reference over a fixed window.

### 21. The Heisenberg analogue of Dahlberg's conjecture

- 作者：Mingming Cao｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44642v1

### 背景/问题
We establish an analogue of Dahlberg's conjecture in the Heisenberg group $\mathbb{H}^n$ ($n \ge 2$). Let $Ω\subset \mathbb{H}^n$ be a $1$-sided chord-arc domain, and let $L = -\mathrm{div}_H(A \nabla_H)$ be a real uniformly elliptic operator satisfying the Dahlberg-Kenig-Pipher (DKP) condition.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The proofs include a blow-up argument yielding exterior corkscrews, Carleson measure estimates based on corona decompositions, and an intrinsic height-flux decomposition whose antisymmetric correction cancels the central commutator.

### 22. WaterCraft: Proprioceptive Fluid-Field Inference Enables Autonomous Marine Navigation

- 作者：Runwei Guan, Di Tian, Xiaoyu Sun, Shaofeng Liang, Xiaolou Sun, Francis Liang, Yixuan Pan, Hongqing Lu 等｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44639v1

### 背景/问题
Autonomous surface vessels support environmental monitoring and maritime operations, yet reliable autonomy at the air-water interface remains elusive. Whereas terrestrial and vision-language policies assume a rigid no-slip ground, underactuated vessels drift across unseen currents, wind and waves amid glare, darkness and fog, leaving real-time control without flow sensors unresolved.

### 方法
Frontier cloud models generalize visually yet fail stabilization owing to uncalibrated propulsion and multi-second latencies, whereas WaterCraft learns emergent up-current crabbing in storm cross-flows and runs in 12 to 16 ms on an embedded Jetson AGX Orin 64GB module. These findings show that autonomy in deformable media requires coupling perception and control to fluid physics rather than scaling rigid-ground models alone.

### 实验/数据
未在摘要中明确给出。

### 结果
We introduce USVDrive, a dual-domain benchmark of 17,181 simulated and real-world trajectories, on which WaterCraft outperforms real-time driving, vision-language, latent-action and modular baselines across all task regimes.

### 结论/启示（面向电商发券、定价、营销算法等应用）
These findings show that autonomy in deformable media requires coupling perception and control to fluid physics rather than scaling rigid-ground models alone.

### 23. The k-page crossing number of the complete graph

- 作者：Philipp Hungerländer｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44632v1

### 背景/问题
In a $k$-page drawing of a graph, all vertices lie on a line and every edge lies in one of $k$ half-planes bounded by this line. We determine the minimum number $ν_k(K_n)$ of crossings in such a drawing of the complete graph: for all $k$ and $n$, $ν_k(K_n)=\frac12\sum_{j=1}^{\lfloor n/k\rfloor}(j-1)(n-1-j)(n-kj)$.

### 方法
The author directed the work, and a large language model developed most of the arguments and wrote the formal proof.

### 实验/数据
未在摘要中明确给出。

### 结果
For large $q$ we also improve the upper bounds for the number of edges of outer $q$-planar and two-layer $q$-planar graphs, and in the second case the new constant is best possible.

### 结论/启示（面向电商发券、定价、营销算法等应用）
The author directed the work, and a large language model developed most of the arguments and wrote the formal proof.

### 24. Analysing foreign information manipulation and interference (FIMI) and disinformation with MISP

- 作者：Alexandre Dulaunoy, Cédric Bonhomme｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44631v1

### 背景/问题
This paper shows how analysts can use MISP, an open-source threat intelligence platform, to investigate foreign information manipulation and interference (FIMI) and disinformation. Evidence that a message circulated may tell us little about who coordinated its spread or what effect it had.

### 方法
未在摘要中明确给出。

### 实验/数据
Recent additions to MISP and its data libraries support this work from initial collection through review, correction and sharing with partners.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results show why analysts need to check that recipients can reconstruct the reasoning behind a shared assessment.

### 25. Evolutionary habitable-zone histories of known exoplanets: pre-main-sequence hot starts and ocean condensation around low-mass stars

- 作者：Javed Iqbal, Ahmed Waqas Zubairi｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44621v1

### 背景/问题
The evolving luminosity of a host star changes where its planets lie relative to the habitable zone (HZ). Population studies of HZ residence times have largely excluded M dwarfs and the pre-main-sequence phase.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Stellar evolution, especially the pre-main-sequence phase, is therefore important to the early water histories of known exoplanets.

### 26. Stateful Layered Decoder for Short-Block LDPC Codes with Conditional Dual-Basis Postprocessing

- 作者：Shuntian Tang, Zesong Fei, Xinyi Wang, Jingxuan Huang, Hua Dang｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44614v1

### 背景/问题
Reliable short-block transmission over doubly dispersive channels requires effective receiver processing to exploit the available channel observations and coding constraints. This paper proposes a decoding scheme for short-block 5G New Radio (NR) low-density parity-check (LDPC) codes, combining stateful row-layered normalized min-sum (NMS) decoding with conditional dual-basis list postprocessing.

### 方法
This paper proposes a decoding scheme for short-block 5G New Radio (NR) low-density parity-check (LDPC) codes, combining stateful row-layered normalized min-sum (NMS) decoding with conditional dual-basis list postprocessing. The proposed decoder is evaluated with both cascaded linear minimum mean-square error (LMMSE) detection and iterative detection and decoding (IDD) based on soft parallel interference cancellation (PIC). AFDM and OFDM are considered under a common NR base graph 2 (BG2) coding and rate-matching framework.

### 实验/数据
Simulation results show that the proposed decoder reduces the block error rate (BLER) in all cases.

### 结果
In particular, the improvement is more pronounced for OFDM, narrowing or reversing some performance gaps observed with conventional flooding decoding.

### 结论/启示（面向电商发券、定价、营销算法等应用）
These results demonstrate the effectiveness of conditional list postprocessing for short-block LDPC decoding and reveal the interaction between decoder design, detection architecture, and waveform characteristics.

### 27. Gradient-Guided Fine-Tuning

- 作者：Dushyant Singh Chauhan, Nils Lukas｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44613v1

### 背景/问题
Supervised fine-tuning (SFT) trains language models to reproduce reference responses token by token, although different reasoning trajectories can support the same correct answer. We introduce Gradient-guided Fine-Tuning (GFT), a method for learning from reference solutions through task-relevant activation alignment.

### 方法
Supervised fine-tuning (SFT) trains language models to reproduce reference responses token by token, although different reasoning trajectories can support the same correct answer. GFT generates a student response and replays both reference and student reasoning through the same model. Gradients of the reference-answer negative log-likelihood identify answer-sensitive directions, while a directional activation-alignment objective guides parameter updates without directly optimizing full-response cross-entropy.

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The code is available at https://anonymous.4open.science/r/GFT/

### 28. A simplified primal-dual weak Galerkin finite element method for div-curl systems with tangential boundary conditions

- 作者：Yujie Liu, Junping Wang｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44611v1

### 背景/问题
The primal-dual weak Galerkin (PDWG) finite element method proposed in [Y.~Liu and J.~Wang, Computers & Mathematics with Applications, 213 (2026), pp.~225--241] approximates div--curl systems with tangential boundary conditions using the primal variable $u$, the weak gradient dual variable $λ$, the weak curl dual variable $q$, and an auxiliary slack variable $s$ that controls the weak divergence of $q$. We show that the slack variable $s$ can be completely eliminated without affecting the approximation of $u$.

### 方法
The primal-dual weak Galerkin (PDWG) finite element method proposed in [Y.~Liu and J.~Wang, Computers & Mathematics with Applications, 213 (2026), pp.~225--241] approximates div--curl systems with tangential boundary conditions using the primal variable $u$, the weak gradient dual variable $λ$, the weak curl dual variable $q$, and an auxiliary slack variable $s$ that controls the weak divergence of $q$.

### 实验/数据
Numerical experiments cover smooth solutions, edge and re-entrant-corner singularities, and domains with nontrivial topology, on all three mesh families; the observed rates agree with the regularity-limited theoretical bounds.

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
Numerical experiments cover smooth solutions, edge and re-entrant-corner singularities, and domains with nontrivial topology, on all three mesh families; the observed rates agree with the regularity-limited theoretical bounds.

### 29. Approximate Graph Networks Contain Exact Dynamic Programs

- 作者：Danilo Numeroso｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44607v1

### 背景/问题
Neural algorithmic reasoning trains networks to execute algorithms, in the hope that they inherit their properties: exact answers, on inputs of any size. Whether this happens is usually judged by accuracy on larger inputs, which measures how well a network imitates the algorithm.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
未在摘要中明确给出。

### 结论/启示（面向电商发券、定价、营销算法等应用）
The main theorems are verified in Lean.

### 30. Scalar curvature rigidity of spherical caps and a sharp inequality for total boundary mean curvature

- 作者：Puskar Mondal, Shing-Tung Yau｜年份：2026｜发布时间：2026-12-28｜来源：arxiv｜相关度分：**2.50**
- 链接：https://arxiv.org/abs/2612.44606v1

### 背景/问题
We prove a scalar curvature rigidity theorem for geodesic balls $D_r$ of radius $r$ in the unit sphere $\mathbb S^n$, $n\geq 3$ using spinor method. Let $(M^n,g)$ be a compact connected spin manifold with scalar curvature $R[g]\geq n(n-1)$ and boundary $Σ$ isometric to $\partial D_r$.

### 方法
未在摘要中明确给出。

### 实验/数据
未在摘要中明确给出。

### 结果
This improves the sufficient radius obtained by Zhang and Zhao to one of order $n^{-1/2}$ in the spin case.

### 结论/启示（面向电商发券、定价、营销算法等应用）
We expect these estimates to be useful in the study of the stability of the Brown--York mass and Wang-Yau mass.
