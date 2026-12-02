# 第16章：策略模拟——README完整中文翻译

> 原始章目录：`16_strategy_simulation/`；原始README：`16_strategy_simulation/README.md`。
> 工作区Git提交：`c842543381feadec9455550168eb8c296756848c`；英文基线Git提交：`fe70d7e1357061d5192389e20cb095ed89dc75e0`。整理日期：2026-12-01。仅静态阅读；所有保存实验**未在本地重新验证**。

> 下文完整翻译原README，保留章节映射、原运行命令与参考文献。运行命令是原作者文档内容，本轮没有执行。进一步的独立辨析见各本02和04。

回测不是策略有效的证明。它是一种有结构的尝试：在现实假设下证明策略会失败；只有经受住这种尝试的结果才值得报告。本章所有内容都遵循这一理解：泄漏检查、执行现实性、成本敏感性与状态诊断，并非事后补上的卫生工作，它们本身就是证据。

本章先构建模拟器，再构建策略，使后续每项结果都能追溯到关于时点、成交、成本与记账的明确规则。随后度量每条规则影响多大，这使两个引擎的分歧能够被理解，而不再神秘。最后讨论足以推翻大多数已报告Sharpe的问题：不只是这条策略看起来好不好，而是在选中它之前究竟看过多少条策略。

## 学习目标

- 把回测形式化为明确的交易协议，涵盖信号时点、执行、再平衡、定仓、成本、约束、数据可用性及基准选择。
- 从协议语义、状态依赖与适用场景区分向量化和事件驱动回测，不把某一种视作普遍优越。
- 构建并解释透明的非ML基线，为后续模型比较提供稳定参照。
- 用核心报告体系评价策略，包括毛净表现、回撤、换手、基线比较、成本敏感性和按状态切片诊断。
- 区分固定策略的估计误差与考虑搜索过程的推断，用置信区间、Deflated Sharpe Ratio与Rademacher Anti-Serum界评价已报告Sharpe是否可信。
- 解释预测质量与交易质量为何可能分离，以及为何仅凭information coefficient不足以选择可部署策略。

## 各节内容

### 16.1 将回测作为证伪

规定本章证据标准：结果的价值来自经受破坏性检验，而非看起来漂亮。没有一本Notebook只属于本节；之后每一本都是这一思想的实例。

### 16.2 明确回测协议

将证伪转成操作检查。只有写明时点、再平衡、定仓、成交、费用与约束，结果才可解释；许多公开分歧实际上来自协议，而非信号质量。

- [`01_backtest_first_principles`](../../16_strategy_simulation/01_backtest_first_principles.ipynb)：用Polars和NumPy构建下一开盘成交、比例费用、现金约束模拟器；十ETF风险调整动量与60/40在相同日期通过同一协议。按事先写下的通过／失败标准评分，其中两项未满足。
- [`08_signal_method_comparison`](../../16_strategy_simulation/08_signal_method_comparison.ipynb)：以固定零阈值和两种分位数规则，将已登记模型预测变成仓位，并测量激活与状态变化频率；两者都不是换手，本本解释原因。
- [`02_futures_backtesting`](../../16_strategy_simulation/02_futures_backtesting.ipynb)：介绍期货特有协议问题：乘数、按张佣金与隔夜交易时段边界。

### 16.3 向量化与事件驱动回测

数组和顺序模拟的区别属于模拟语义，而不是库名。即使策略看起来不变，现金释放、订单顺序、成交约定和状态依赖都会改变结果。

- [`03_single_asset_vectorbt`](../../16_strategy_simulation/03_single_asset_vectorbt.ipynb)：VectorBT下日线BTC/USDT的RSI均值回归，与相同资金和费用的买入持有比较；阈值扫描面在一个方向平坦、另一方向不平。
- [`04_single_asset_ml4t_backtest`](../../16_strategy_simulation/04_single_asset_ml4t_backtest.ipynb)：事件驱动引擎实现同一规则，与向量化逐bar匹配，并对账交易日志、计算已平仓交易最大有利／不利偏离。
- [`05_stateful_strategies`](../../16_strategy_simulation/05_stateful_strategies.ipynb)：三种逻辑无法表达为单一数组操作的策略：读取自身已实现盈亏的Kelly定仓、由主腿实际成交决定对冲腿的双腿配对，以及回撤熔断。
- [`02_futures_backtesting`](../../16_strategy_simulation/02_futures_backtesting.ipynb)：有乘数模拟与重放相同计划张数的单位乘数反事实。
- [`06_framework_parity`](../../16_strategy_simulation/06_framework_parity.ipynb)：同ETF策略用数组与顺序引擎运行，匹配每成交美元成本；差距持续累积而非来回震荡。
- [`07_engine_divergence_anatomy`](../../16_strategy_simulation/07_engine_divergence_anatomy.ipynb)：逐次改变一个配置字段——份额舍入、佣金余量、成交顺序、调仓模式——并测量影响。某字段测得恰好零，是因为执行器令其不可达，这与影响小是不同事实。
- [`15_lean_engine_parity`](../../16_strategy_simulation/15_lean_engine_parity.ipynb)、[`17_backtrader_zipline_engine_parity`](../../16_strategy_simulation/17_backtrader_zipline_engine_parity.ipynb)、[`18_vectorbt_engine_parity`](../../16_strategy_simulation/18_vectorbt_engine_parity.ipynb)：跨框架审计中的LEAN、Backtrader／Zipline和VectorBT切片；将成交、估值、终值与匹配ML4T profile比较，明确披露不支持的资产模型，而非近似替代。
- [`16_case_study_lean_parity`](../../16_strategy_simulation/16_case_study_lean_parity.ipynb)：汇集全部审计，包括五引擎、五案例的引擎内部运行时间比较。

### 16.4 可审计的非ML基线

以刻意简单的ETF规则奠基，后续模型便有诚实的参照，而非弱小或不断变化的靶子。

- [`01_backtest_first_principles`](../../16_strategy_simulation/01_backtest_first_principles.ipynb)：建立基线，以同一协议与60/40比较。

### 16.5 理解绩效指标

定义本书后续报告体系。贡献不在公式，而在坚持把毛净表现、Sharpe不确定性、换手与基线比较放进同一报告。

- [`09_performance_reporting`](../../16_strategy_simulation/09_performance_reporting.ipynb)：从协议匹配的BTC回测组装报告，包括相对基准累计收益、暴露、回撤、滚动Sharpe、月收益及日收益分布。
- [`04_single_asset_ml4t_backtest`](../../16_strategy_simulation/04_single_asset_ml4t_backtest.ipynb)：将交易日志与引擎自身会计对账，使报告可审计。

### 16.6 诊断经济价值

汇总表现可能危险地不完整。两个诊断揭示隐藏内容：不同市场条件下如何分布，以及成本假设更高后还剩多少。

- [`10_regime_backtest_analysis`](../../16_strategy_simulation/10_regime_backtest_analysis.ipynb)：按波动与趋势状态拆基线，以log收益按状态分解最差回撤，发现危机尾部不比普通尾部差——因为曲线平坦时买债的规则已经很少暴露于股票危机日。
- [`14_cost_sensitivity`](../../16_strategy_simulation/14_cost_sensitivity.ipynb)：在每个成本网格点重跑，以两种方式报告盈亏平衡费，并按美元解释毛净差；费用支付额不等于费用造成的全部成本。

### 16.7 统计推断与回测过拟合

将过拟合从模型阶段扩展到策略阶段：即使没有优势，在多个变体间挑选也会膨胀表面Sharpe。推断必须计入搜索的整个族，而不只是胜出候选。

- [`11_sharpe_ratio_inference`](../../16_strategy_simulation/11_sharpe_ratio_inference.ipynb)：单条固定策略Sharpe的抽样分布、含偏度峰度的标准误，以及目标Sharpe需要多少历史才能与零区分。
- [`12_dsr_validation`](../../16_strategy_simulation/12_dsr_validation.ipynb)：Deflated Sharpe Ratio和回测过拟合概率；同一已观察Sharpe按试验数量收缩，以及用组合对称交叉验证估计过拟合概率。
- [`13_ras_protocol`](../../16_strategy_simulation/13_ras_protocol.ipynb)：Rademacher Anti-Serum界按整个候选族复杂度而非试验数量收费，因此惩罚每个候选，而不只是最大者。

### 16.8 小结

重申回测是一种证伪纪律，把基线交给第17—19章。

## 运行Notebook

以下为原文命令，仅为完整翻译保留；本轮没有执行。

```bash
# 从仓库根目录
uv run python 16_strategy_simulation/<notebook>.py

# 测试模式：通过Papermill缩减数据
uv run pytest tests/test_chapter_notebooks.py -v -k "16_strategy_simulation"

# 无界面模式
MPLBACKEND=Agg PLOTLY_RENDERER=json uv run python 16_strategy_simulation/<notebook>.py
```

> 四本一致性Notebook（15—18）读取已提交审计产物`resources/framework_parity_audit.json`，不调用外部引擎。重新生成该产物需要安装LEAN、Backtrader、Zipline Reloaded和两种VectorBT版本，超出`ml4t`镜像范围。

## 依赖关系

**上游：** 第6章定义这些回测评分所用策略条款表；第7章§7.5介绍information coefficient，它与交易质量的分离是本章反复讨论的问题。

**下游：** 第17章组合构建、第18章交易成本、第19章风险管理都基于这里的模拟器与报告体系。第18章将§16.6固定成本费率替换为依赖订单规模与市场成交量的模型。

**主要库：** `ml4t-backtest`提供事件驱动引擎、配置与交易分析；`ml4t-diagnostic`提供组合统计、Sharpe推断、DSR、Rademacher界与报告图形；`vectorbt`用于向量化比较；全章还使用`polars`、`numpy`与`plotly`。

## 参考文献

原文作者、书目名、年份、期刊及引用链接如下保留，便于检索。


- **Andrew Ang and Geert Bekaert** (2002). [International Asset Allocation With Regime Shifts](https://doi.org/10.1093/rfs/15.4.1137). *Review of Financial Studies*.
- **Andrew W. Lo** (2002). [The Statistics of Sharpe Ratios](https://doi.org/10.2469/faj.v58.n4.2453).
- **Ashwin Alankar et al.** (2023). [Fairy Tails: Lessons from 150 Years of Drawdowns](https://doi.org/10.3905/jpm.2023.1.503). *The Journal of Portfolio Management*.
- **Campbell R. Harvey et al.** (2016). [...and the Cross-Section of Expected Returns](https://doi.org/10.1093/rfs/hhv059). *Review of Financial Studies*.
- **David H. Bailey and Marcos Lopez de Prado** (2012). [The Sharpe Ratio Efficient Frontier](https://doi.org/10.2139/ssrn.1821643).
- **David H. Bailey and Marcos Lopez de Prado** (2014). [The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality](https://doi.org/10.2139/ssrn.2460551).
- **David H. Bailey et al.** (2014). [Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance](https://doi.org/10.1090/noti1105). *Notices of the American Mathematical Society*.
- **David H. Bailey et al.** (2015). [The Probability of Backtest Overfitting](https://doi.org/10.2139/ssrn.2326253).
- **Giuseppe A. Paleologo** (2025). The Elements of Quantitative Investing. *John Wiley & Sons*.
- **Halbert White** (2000). [A Reality Check for Data Snooping](https://www.jstor.org/stable/2999444). *Econometrica*.
- **Jacques Joubert et al.** (2024). [Enhanced Backtesting for Practitioners](https://doi.org/10.3905/jpm.2024.1.637). *The Journal of Portfolio Management*.
- **Jacques Joubert et al.** (2024). [The Three Types of Backtests](https://doi.org/10.2139/ssrn.4897573).
- **Marcos Lopez de Prado** (2018). Advances in Financial Machine Learning. *John Wiley & Sons*.
- **Marcos Lopez de Prado et al.** (2025). [How to Use the Sharpe Ratio](https://doi.org/10.2139/ssrn.5520741).
- **Narasimhan Jegadeesh and Sheridan Titman** (1993). [Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency](https://doi.org/10.1111/j.1540-6261.1993.tb04702.x). *The Journal of Finance*.
- **Peter Reinhard Hansen** (2005). [A Test for Superior Predictive Ability](https://doi.org/10.1198/073500105000000063). *Journal of Business & Economic Statistics*.
- **R. David McLean and Jeffrey Pontiff** (2016). [Does Academic Research Destroy Stock Return Predictability?](https://doi.org/10.1111/jofi.12365). *Journal of Finance*.
- **Sture Holm** (1979). [A Simple Sequentially Rejective Multiple Test Procedure](https://www.jstor.org/stable/4615733). *Scandinavian Journal of Statistics*.
- **Yoav Benjamini and Yosef Hochberg** (1995). [Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing](https://www.jstor.org/stable/2346101). *Journal of the Royal Statistical Society. Series B (Methodological)*.