# 第14章：潜在因子模型——README完整中文翻译

> 原始章目录：`14_latent_factors/`；原始README：[README.md](/Users/machengqian/code/machine-learning-for-trading-frog/14_latent_factors/README.md)。
> 工作区Git：`c842543381feadec9455550168eb8c296756848c`；英文基线Git：`fe70d7e1357061d5192389e20cb095ed89dc75e0`；日期2026-12-01。全部原本与两个提交一致。仅静态阅读，保存结果**未在本地重新验证**。

> 下文忠译原README，保留章节映射、命令、原运行环境记录和参考文献。运行命令与GPU耗时均属于原作者说明，本轮没有执行，也不代表当前电脑硬件或复现结果。

已发表的收益预测变量有数百个，本章不问该选哪些，而问更先的问题：给定收益与特征面板，能够由数据自身恢复什么共同结构，又能相信这些结构说明什么？

六种估计器中有四种共享本章三阶段安排，在阶段1内部有所不同，但差别形式并不相同。PCA最大化解释协方差，RP-PCA加入定价误差惩罚改变目标；IPCA改变参数化，让载荷是特征线性函数；条件自编码器把该映射变为非线性。SDF与监督自编码器完全离开这一安排：一个直接学习定价对象，一个端到端预测收益。本章比较这些估计器时，不存在一个可单独解释结果的唯一差别。

本章反复区分解释协方差与给收益定价。一个成分可承载面板大部分方差，却不含任何预期收益；低方差方向也可能被定价。这里好几本最终区间跨零，会如实报告，而非只报告点估计先后。

## 学习目标

- 区分解释协方差的因子和被定价因子，解释其对预测、风险分解和交易的重要性。
- 对收益面板实现PCA，把主成分解释为风险维度或特征组合，诊断协方差噪声、成分选择和载荷不稳定。
- 解释IPCA与RP-PCA如何通过特征条件化beta、定价误差惩罚扩展PCA，并判断何时比单纯方差最大化合适。
- 实现验证选择检查点及集成平均的条件自编码器，分开重构质量和前瞻排序能力。
- 解释对抗SDF估计如何施加无套利限制，以及目标与重构有何差异。
- 跨面板和目标比较潜在估计器，如实阅读区间重叠的比较。

## 各节内容

### 14.1 为什么需要潜在因子

把因子动物园重新定位为建模而非筛选问题，引入解释协方差与被定价因子的区别。它组织本章其余内容。

### 14.2 用PCA提取潜在因子

介绍线性代数核心及其在金融面板中的失效点：高维协方差噪声、方差与定价差异、跨样本成分变化。

- [`01_pca_equity_sectors`](../../14_latent_factors/01_pca_equity_sectors.ipynb)：行业ETF收益PCA，含载荷bootstrap区间和因子结构滚动分解。将成分读为市场和轮动，在解释每个载荷前先问是否可与零区分。

### 14.3 股票策略的特征组合

把特征向量视作组合权重，使分解能用于风险模型或统计套利。

- [`02_eigenportfolios`](../../14_latent_factors/02_eigenportfolios.ipynb)：对最流动500美股做PCA，产生总敞口归一化组合、行业载荷、HPCA、残差持续性及两速度协方差。滚动分解区分符号任意性与真实子空间漂移，即“成分翻号”与“成分改变”的区别；报告风险分解而不附交易主张。

### 14.4 解读收益率曲线

PCA最清楚的经验成功之一。水平、斜率、曲率解释几乎全部曲线变化，这也是固定收益中潜在因子最少受争议的原因。

- [`03_yield_curve_decomposition`](../../14_latent_factors/03_yield_curve_decomposition.ipynb)：分解国债收益率变化为三成分，并用于因子对冲。全过程为描述，没有目标、模型选择或绩效主张，并解释为什么不适用训练／测试切分。

### 14.5 用高级模型连接经济与统计

IPCA与RP-PCA是越过普通方差提取的两步：前者让特征决定时变beta，后者把目标倾向于被定价方向。

- [`04_ipca`](../../14_latent_factors/04_ipca.ipynb)：在已知载荷矩阵的合成面板上交替最小二乘，可对真值检查子空间恢复，而非凭断言。再把估计因子经过本章三阶段预测，不假定其可预测。
- [`05_rp_pca`](../../14_latent_factors/05_rp_pca.ipynb)：构造修正协方差矩阵，扫描定价误差权重。分别报告训练均值拟合与评价重构，并打印各自跨度，因为两者变化幅度悬殊，自动缩放轴会隐藏这一点。

### 14.6 条件自编码器

同一家族的非线性成员：保留条件因子结构，仅将线性载荷映射换成网络。

- [`06_conditional_autoencoder`](../../14_latent_factors/06_conditional_autoencoder.ipynb)：特征上的beta网络，与联合估计管理组合上的因子网络，以同期重构训练；单独逐步前推适配器预测下一因子实现值。集成在资产预测曲面平均，绝不直接平均载荷，因为各成员有自己的旋转。

### 14.7 SDF与监督自编码器

两种模型因相反原因离开三阶段：SDF直接定价，不留下需要预测的因子历史；监督自编码器直接预测，没有因子中间层。

- [`07_stochastic_discount_factor`](../../14_latent_factors/07_stochastic_discount_factor.ipynb)：组合权重网络与对抗矩网络训练，另用beta网络给资产级预测头。将评价定价核的因子Sharpe和定价误差，与评价排序的rank IC分开。
- [`08_supervised_autoencoder`](../../14_latent_factors/08_supervised_autoencoder.ipynb)：重构与两个分类头共享一个瓶颈。每验证折按最长标签期purge，测试在相同长度第二道embargo之后。逐跨度AUC带分块bootstrap区间，因重叠标签会使天真区间过窄。

### 14.8 案例洞见

将潜在估计器与第11—13章监督家族并列时，已登记案例证据说明什么。

- [`09_case_study_insights`](../../14_latent_factors/09_case_study_insights.ipynb)：读取案例registries，不训练。每个排序由Notebook打印，不预先写进正文，registry重建后数字变化不留下过时句子。潜在与监督差异在timestamp—entity键内连接后计算，每项差使用同一资产、同一日期。

### 14.9 小结

四种适配器方法共享阶段2／3；本章比较是选择后的验证诊断，不是留出测试。

## 运行Notebook

以下原命令仅保留供理解，未执行。

```bash
# 从仓库根目录
uv run python 14_latent_factors/<notebook>.py

# 测试模式：通过Papermill减少数据
uv run pytest tests/test_chapter_notebooks.py -v -k "14_latent_factors"
```

> `06_conditional_autoencoder`、`07_stochastic_discount_factor`、`08_supervised_autoencoder`在GPU训练。06用`ml4t-py312`镜像，另外两本用`ml4t-gpu`；其他六本仅CPU，在`ml4t`下运行。
>
> 以下墙钟时间和峰值进程内存由**原作者机器**（NVIDIA RTX 3090）测得。内存为最大进程的主机RSS，不是显存，也不是本次测量。
>
> |Notebook|墙钟时间|峰值RSS|
> |---|---|---|
> |`01_pca_equity_sectors`|15秒|1.0 GB|
> |`02_eigenportfolios`|19秒|2.9 GB|
> |`03_yield_curve_decomposition`|8秒|1.0 GB|
> |`04_ipca`|27秒|1.0 GB|
> |`05_rp_pca`|12秒|1.1 GB|
> |`06_conditional_autoencoder`|2分2秒|3.7 GB|
> |`07_stochastic_discount_factor`|50秒|3.7 GB|
> |`08_supervised_autoencoder`|6分45秒|4.6 GB|
> |`09_case_study_insights`|13秒|1.1 GB|
>
> 不需要API密钥。04生成合成面板，不读取数据集。
>
> 09读取各案例`case_studies/<cs>/run_log/registry.db`及运行产生的预测产物，预期潜在因子流水线已填好记录。某案例没有潜在因子注册行时，覆盖图中不出现该案例，而非判失败。

## 参考文献

原作者、年份、题名、期刊和链接保留如下，便于检索。


- **Alexander Swade et al.** (2023). [Factor Zoo (.zip)](https://doi.org/10.2139/ssrn.4605976).
- **Amit Goyal** (2012). [Empirical cross-sectional asset pricing: a survey](https://doi.org/10.1007/s11408-011-0177-7). *Financial Markets and Portfolio Management*.
- **Andrew Y. Chen** (2024). [Most claimed statistical findings in cross-sectional return predictability are likely true](http://arxiv.org/abs/2206.15365).
- **Antoine Didisheim et al.** (2023). [Complexity in Factor Pricing Models](https://doi.org/10.3386/w31689).
- **Bryan T. Kelly et al.** (2019). [Characteristics are covariances: A unified model of risk and return](https://doi.org/10.1016/j.jfineco.2019.05.001). *Journal of Financial Economics*.
- **Bryan T. Kelly et al.** (2025). [Artificial Intelligence Asset Pricing Models](https://doi.org/10.3386/w33351).
- **Campbell R. Harvey** (2017). [Presidential Address: The Scientific Outlook in Financial Economics](https://doi.org/10.1111/jofi.12530). *The Journal of Finance*.
- **Campbell R. Harvey and Yan Liu** (2019). [A Census of the Factor Zoo](https://doi.org/10.2139/ssrn.3341728).
- **Campbell R. Harvey et al.** (2016). [...and the Cross-Section of Expected Returns](https://doi.org/10.1093/rfs/hhv059). *Review of Financial Studies*.
- **Damian Kisiel et al.** (2023). [Portfolio Transformer for Attention-Based Asset Allocation](https://doi.org/10.1007/978-3-031-23492-7_6). *Springer International Publishing*.
- **Eugene F. Fama and Kenneth R. French** (1993). [Common risk factors in the returns on stocks and bonds](https://doi.org/10.1016/0304-405X(93)90023-5). *Journal of Financial Economics*.
- **Eugene F. Fama and Kenneth R. French** (2015). [A five-factor asset pricing model](https://doi.org/10.1016/j.jfineco.2014.10.010). *Journal of Financial Economics*.
- **Francisco Barillas and Jay Shanken** (2018). [Comparing Asset Pricing Models](https://www.jstor.org/stable/26654648). *The Journal of Finance*.
- **Giuseppe A. Paleologo** (2025). The Elements of Quantitative Investing. *John Wiley & Sons*.
- **Gregory Connor and Robert Korajczyk** (2009). Factor Models of Asset Returns.
- **Guanhao Feng et al.** (2020). [Taming the Factor Zoo: A Test of New Factors](https://doi.org/10.1111/jofi.12883). *The Journal of Finance*.
- **Jinho Baik et al.** (2005). [Phase transition of the largest eigenvalue for nonnull complex sample covariance matrices](https://doi.org/10.1214/009117905000000233). *The Annals of Probability*.
- **John H. Cochrane** (2011). [Presidential Address: Discount Rates](https://doi.org/10.1111/j.1540-6261.2011.01671.x). *The Journal of Finance*.
- **Kewei Hou et al.** (2015). [Digesting Anomalies: An Investment Approach](https://doi.org/10.1093/rfs/hhu068). *The Review of Financial Studies*.
- **Kewei Hou et al.** (2020). [Replicating Anomalies](https://doi.org/10.1093/rfs/hhy131). *The Review of Financial Studies*.
- **Kewei Hou et al.** (2021). [An Augmented q-Factor Model with Expected Growth*](https://doi.org/10.1093/rof/rfaa004). *Review of Finance*.
- **Luyang Chen et al.** (2021). [Deep Learning in Asset Pricing](https://doi.org/10.48550/arXiv.1904.00745).
- **Marco Avellaneda** (2019). [Hierarchical PCA and Applications to Portfolio Management](https://doi.org/10.48550/arXiv.1910.02310).
- **Marco Avellaneda and Jeong-Hyun Lee** (2010). [Statistical arbitrage in the US equities market](https://doi.org/10.1080/14697680903124632). *Quantitative Finance*.
- **Martin Lettau and Markus Pelger** (2020). [Estimating latent asset-pricing factors](https://doi.org/10.1016/j.jeconom.2019.08.012). *Journal of Econometrics*.
- **Matteo Bagnara** (2024). [Asset Pricing and Machine Learning: A critical review](https://doi.org/10.1111/joes.12532). *Journal of Economic Surveys*.
- **Nikolay Gospodinov et al.** (2014). [Misspecification-Robust Inference in Linear Asset-Pricing Models with Irrelevant Risk Factors](https://doi.org/10.1093/rfs/hht135). *The Review of Financial Studies*.
- **Nikolay Gospodinov et al.** (2017). [Spurious Inference in Reduced‐Rank Asset‐Pricing Models](https://ideas.repec.org//a/wly/emetrp/v85y2017ip1613-1628.html). *Econometrica*.
- **R. David McLean and Jeffrey Pontiff** (2016). [Does Academic Research Destroy Stock Return Predictability?](https://doi.org/10.1111/jofi.12365). *Journal of Finance*.
- **Robert B. Litterman and Josè Scheinkman** (1991). [Common Factors Affecting Bond Returns](https://doi.org/10.3905/jfi.1991.692347). *The Journal of Fixed Income*.
- **Ryan Engel et al.** (2025). [Scaling Conditional Autoencoders for Portfolio Optimization via Uncertainty-Aware Factor Selection](https://doi.org/10.1145/3768292.3770415). *ACM*.
- **Shihao Gu et al.** (2019). [Autoencoder Asset Pricing Models](https://doi.org/10.2139/ssrn.3335536).
- **Shihao Gu et al.** (2020). [Empirical Asset Pricing via Machine Learning](https://doi.org/10.1093/rfs/hhaa009). *The Review of Financial Studies*.
- **Stefano Giglio et al.** (2021). [Test Assets and Weak Factors](https://papers.ssrn.com/abstract=3884696).
- **Svetlana Bryzgalova et al.** (2025). [Forest through the Trees: Building Cross-Sections of Stock Returns](https://doi.org/10.1111/jofi.13477). *The Journal of Finance*.
- **Theis Ingerslev Jensen et al.** (2022). Is There a Replication Crisis in Finance?.
- **Thomas M. Idzorek et al.** (2024). [Domesticating the Factor Zoo with Economic Theory](https://doi.org/10.3905/jpm.2024.51.1.097). *The Journal of Portfolio Management*.
- **Yoontae Hwang et al.** (2025). [Deep Learning in Asset Management: Architectures, Applications, and Challenges](https://doi.org/10.3905/jpm.2025.1.780). *The Journal of Portfolio Management*.