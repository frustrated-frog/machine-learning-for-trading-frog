原始章节：`08_financial_features/README.md`。英文基准 Git `fe70d7e1357061d5192389e20cb095ed89dc75e0`；当前核读 Git `c842543381feadec9455550168eb8c296756848c`，章节README及8本Notebook在两版本间逐字节相同。日期2026-12-01。仅静态阅读，不运行Notebook、加载器或训练，不安装依赖或下载数据集。保存结果均未在本地重新验证。

以下为【原文翻译】；经验主张忠实保留，边界见各Notebook独立教材。

# 第8章：金融特征工程

本章的核心价值，是提供一种有纪律的方法，从交易叙事走向特征规格。三步过滤——期限对齐、驱动机制假说、角色区分——把特征设计从搜集指标转成明确的假说设计；参考框架、表示方式和聚合这几个旋钮，则让读者看清哪些选择改变含义，哪些主要用于平滑噪声。

## 学习目标

- 用期限对齐、驱动假说与角色区分，将交易假说转成有文档的特征规格。
- 按经济主张和执行期限选择参考框架、表示及聚合，并区分改变假说与控制噪声的选择。
- 区分信号特征与状态变量，判断各自何时作为边际变量、交互项或条件变量。
- 在价格派生、结构／跨工具及情境数据家族中设计代表性规格，明确时间假设和失效方式。
- 用门控、缩放和条件变体将信号与状态结合，评估交互是否提供增量信息。
- 对慢变与修订数据落实历史时点纪律，包含报告滞后、事件时点与数据版本可得性规则。
- 用一次一个旋钮的探索、家族内去重和考虑多重检验的筛选，控制特征搜索自由度。

## 8.1 捕捉与配置经济驱动

本节构成本章的核心价值：以有纪律的方法从交易叙事走向特征规格。期限对齐、驱动假说、角色区分这三步，将指标搜集变成明确的假说设计；参考框架、表示与聚合旋钮则说明哪些选择改变含义，哪些主要平滑噪声。

## 8.2 价格派生特征

从最小市场数据集构建可复用的趋势、反转、波动、流动性与微观结构家族。价值不仅是列举信号，而是展示每类如何编码一个具体经济主张、在哪些期限起作用，以及忽略成本、延迟和状态变化时如何失效。

- `01_price_volume_features`：单资产价量历史衍生的核心家族，是大多数量化策略的基础，适用于各类可交易工具。
- `02_microstructure_features`：刻画日频OHLCV看不到的动态，代理流动性、信息流与执行质量。

## 8.3 结构与跨工具特征

超越单序列变换，进入合约、资产和衍生品市场之间的关系。Carry、相对价值、领先滞后与期权隐含量扩展有经济含义的特征空间；到期对齐、同类集合和曲面政策本身是研究假说的一部分，不是实现细节。

- `03_structural_cross_instrument_features`：需要单资产价格以外数据的期限结构、跨工具关系和衍生品隐含量；这些信息在单一价格历史中不可见。

## 8.4 情境与慢变特征

基本面、日历和宏观变量主要作为状态条件化较快信号。本节将历史时点正确性设为中心约束：慢数据可能比快数据更危险，报告延迟、修订与重复值很容易制造虚假证据。

- `04_fundamentals_macro_calendar`：SEC XBRL基本面（带历史时点ASOF对齐的价值／质量因子）、FRED宏观（收益率曲线、VIX状态、信用利差及发布滞后处理）和日历编码（周期sin/cos、事件接近程度）。

## 8.5 跨家族特征类型与直接聚合的局限

本节划定概念边界：何时确定性的滚动变换已经足够，何时潜在状态、条件动态、周期强度或路径形状等隐结构需要拟合模型与学习表示，为第9章铺路而不重复它。

## 8.6 组合特征与控制搜索

继特征设计语法后，这是本章第二个主要贡献。实际改进常来自信号×状态交互，但交互迅速扩大自由度；门控、缩放、条件变体、去重和一次一个旋钮的纪律，是让搜索可信的必要手段。

- `05_feature_selection`：回看期、变换和交互产生许多候选，系统选择与去重将其缩减为集中的、可用于生产的集合。
- `06_robustness_sensitivity`：通过参数扫描、状态条件化及信号×状态交互，评价对参数、状态和实现变化的稳健性。
- `07_event_studies`：测量信号触发、宏观公告或业绩等事件周边异常收益，评价预测力，是验证交易信号的重要方法。
- `case_study_feature_summary`：跨案例清单，包含特征数、家族热图（各处都有的动量／波动／收益、期货／FX的carry、期权案例的隐含量），及将注册表各案例最佳IC与资产池元数据结合的广度—IC视图（基本定律IR≈IC×√BR）。

## 运行Notebook（原文说明，本轮不执行）

```bash
# 从仓库根目录运行
uv run python 08_financial_features/<notebook>.py

# 测试模式：通过Papermill使用缩小数据
uv run pytest tests/test_chapter_notebooks.py -v -k "08_financial_features"
```

> 内存提示：`03_structural_cross_instrument_features`扫描AlgoSeek标普500期权曲面时峰值RSS约7.4GB，8.3节建议至少8GB系统内存。以上是原作者运行说明，本轮未测量。

## 原参考文献（保留作者、标题与链接）

- **Albert S. Kyle** (1985). [Continuous Auctions and Insider Trading](https://doi.org/10.2307/1913210). *Econometrica*.
- **Andrew Ang and Allan Timmermann** (2011). [Regime Changes and Financial Markets](https://doi.org/10.2139/ssrn.1919497).
- **Ari Levine and Lasse Heje Pedersen** (2016). [Which Trend Is Your Friend?](https://doi.org/10.2469/faj.v72.n3.3). *Financial Analysts Journal*.
- **Brian Hurst et al.** A Century of Evidence on Trend-Following Investing.
- **Campbell R. Harvey et al.** (2016). [...and the Cross-Section of Expected Returns](https://doi.org/10.1093/rfs/hhv059). *Review of Financial Studies*.
- **Clifford S. Asness et al.** (2013). [Value and Momentum Everywhere](https://www.jstor.org/stable/42002613). *The Journal of Finance*.
- **David Easley et al.** (2021). [Microstructure in the Machine Age](https://doi.org/10.1093/rfs/hhaa078). *The Review of Financial Studies*.
- **Dennis Yang and Qiang Zhang** (2000). [Drift‐Independent Volatility Estimation Based on High, Low, Open, and Close Prices](https://doi.org/10.1086/209650). *The Journal of Business*.
- **Eugene F. Fama and Kenneth R. French** (1992). [The Cross-Section of Expected Stock Returns](https://doi.org/10.1111/j.1540-6261.1992.tb04398.x). *The Journal of Finance*.
- **Giuseppe A. Paleologo** (2025). The Elements of Quantitative Investing. *John Wiley & Sons*.
- **Joseph D. Piotroski** (2000). [Value Investing: The Use of Historical Financial Statement Information to Separate Winners from Losers](https://doi.org/10.2307/2672906). *Journal of Accounting Research*.
- **Marcos Lopez de Prado** (2018). Advances in Financial Machine Learning. *John Wiley & Sons*.
- **Mark B. Garman and Michael J. Klass** (1980). [On the Estimation of Security Price Volatilities from Historical Data](https://www.jstor.org/stable/2352358). *The Journal of Business*.
- **Michael Parkinson** (1980). [The Extreme Value Method for Estimating the Variance of the Rate of Return](https://doi.org/10.1086/296071). *The Journal of Business*.
- **Narasimhan Jegadeesh and Sheridan Titman** (1993). [Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency](https://doi.org/10.1111/j.1540-6261.1993.tb04702.x). *The Journal of Finance*.
- **Peter Carr and Liuren Wu** (2009). [Variance Risk Premiums](https://doi.org/10.1093/rfs/hhn038). *The Review of Financial Studies*.
- **Rama Cont et al.** (2014). [The Price Impact of Order Book Events](https://doi.org/10.1093/jjfinec/nbt003). *Journal of Financial Econometrics*.
- **Robert Novy-Marx** (2015). [Fundamentally, Momentum is Fundamental Momentum](https://doi.org/10.3386/w20984).
- **Yakov Amihud** (2002). [Illiquidity and stock returns: cross-section and time-series effects](https://doi.org/10.1016/S1386-4181(01)00024-6). *Journal of Financial Markets*.
- **Zura Kakushadze et al.** (2015). [101 Formulaic Alphas](https://doi.org/10.2139/ssrn.2701346).
