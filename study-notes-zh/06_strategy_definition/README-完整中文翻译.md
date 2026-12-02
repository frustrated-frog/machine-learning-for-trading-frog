# 第6章 README 完整中文翻译：策略研究框架

原始文件：`06_strategy_definition/README.md`。核读 Git：`c842543381feadec9455550168eb8c296756848c`；另与 `fe70d7e1357061d5192389e20cb095ed89dc75e0` 核对来源，本README逐字节相同。编写日期：2026-12-01。以下为【原文翻译】，保留原有结构、链接、公式及引用的用途。命令只作为原文保留，没有执行。源 Notebook 与配套 Python 均只读；具体实验结果只静态阅读仓库保存输出，未在本地重新验证。

## 第6章：策略研究框架

本章确立核心论点：交易策略不只是一个信号或模型，而是一套可执行的决策过程。它必须按照决策时点定义，并按仿佛已经实盘运行的方式评价。本章区分实时交易循环与研究循环，解释若要让历史检验对未来行为有所启示，为什么必须进行有纪律的迭代。案例覆盖不同资产类别、决策节奏和市场结构，让读者及早看到：相同研究逻辑必须经得起非常不同的实施环境。

## 学习目标

- 将策略想法放到策略地图上：联系相应策略族、可能的优势来源，以及主要的可行性约束与失败模式。
- 按照决策时点定义可版本追溯的交易设置：哪些资产可交易、何时决策、哪些信息可以使用、分数如何转为持仓，以及哪些约束和成本具有实质影响。
- 从经济意义上定义“更好”，研究和评估中分别明确模型诊断、信号诊断与策略结果的职责。
- 设计保持时间顺序、防止重叠泄漏、将模型选择与最终表现估计分离的时间序列评估协议。
- 先建立范围狭窄的基线检查点，检查时点、覆盖率与交易强度的合理性，再扩展搜索空间。
- 用简单的试验分类和自动运行记录，使搜索可审计、可复现且可以计数。

## 各节内容

### 6.1 用 ML4T 工作流从想法走向证据

本节提出本章的核心论点：策略不只是信号或模型，而是必须按决策时点定义、并仿真实盘评价的可执行决策过程。它区分实时交易循环和研究循环，说明若历史检验要对未来行为有意义，有纪律的迭代为何重要。不同资产、节奏和市场结构的案例将流程具体化，让读者看到相同研究逻辑必须适应不同实施环境。

### 6.2 策略与优势来源的分类

本节帮助读者在建模前分类想法。策略族充当可行性过滤器，优势来源充当持久性过滤器：两者共同要求研究者不仅问某种模式能否回测，还要问它在经济上是否合理、能否实施，以及在成本、约束和竞争之后是否可能持续。其价值是将策略设计从宽泛叙事，转为带有明确失败模式、可以检验的经济假说。

### 6.3 定义交易设置

本节把策略地图转变为可版本追溯的交易设置。核心贡献是：可比性需要固定不变量，包括可交易规则、决策日程、分数到交易的映射、约束和重要成本组成。区分参数调优与机制变化尤其重要，因为这使读者有原则地判断：自己仍在改进同一策略，还是已经悄悄改变策略结构。

### 6.4 设定目标与评价指标

本节澄清策略研究中的“更好”究竟是什么。主要贡献是区分模型诊断、信号诊断和策略结果，避免用一个指标回答互不相容的问题。这会减少直接针对模拟组合结果优化每一个细节的诱惑，而后者是最容易使回测过拟合的方式之一。

### 6.5 时间序列评估协议

这是本章的方法论核心。先解释金融时间序列中标准独立同分布验证为什么失效，再介绍 walk-forward、标签与特征缓冲、封存留出集、嵌套 walk-forward 及组合式变体。本节将“样本外”从口号转为真正的协议，包含信息可用性规则、时间顺序，以及模型选择与最终表现估计的治理边界。

### 6.6 建立基线检查点

范围狭窄的基线并不是弱起点，而是治理工具。在大规模搜索前，先检查时点、覆盖率和交易强度的合理性，及早排除脆弱的交易设置，再逐渐扩大特征集合或模型类别。基线设计因此是避免在无效或经济上不合理的研究线上浪费精力的方法。

### 6.7 搜索记账与运行日志

本节让实验可审计。其价值不止是软件工程意义的可复现，还包括统计意义上可以计数的搜索：如果希望表现声明在迭代后仍然可信，就必须知道尝试了什么、如何选择、哪些数据留作确认。策略、试验族、试验和运行的分类，为这些记录提供了具体语言。

## Notebook

| Notebook | 教学内容 | 对应小节 |
|---|---|---|
| [`01_where_ideas_come_from`](../../06_strategy_definition/01_where_ideas_come_from.ipynb) | 从故事到可测量的特征：指出策略的优势来源，使用 SLOW／WRONG／RISK 分类，再以分位数组条件收益、分时期压力检查和换手检查，研究跨资产动量是否留下痕迹。 | §6.1–§6.2 |
| [`02_cv_foundations`](../../06_strategy_definition/02_cv_foundations.ipynb) | 从第一原理理解 walk-forward：决策时点信息可用性、标签缓冲即purging、特征缓冲即embargo、日历感知切分、嵌套walk-forward与CPCV。 | §6.5 |
| [`03_case_study_overview`](../../06_strategy_definition/03_case_study_overview.ipynb) | 九个案例的跨策略汇总：资产类别、资产池、成本类别、评估协议及预测覆盖时间线，即图6.5。 | §6.3 |

## 运行 Notebook

以下保留原命令以便理解作者运行方式，**本轮没有执行**。

```bash
# 从仓库根目录运行
uv run python 06_strategy_definition/<notebook>.py

# 测试模式：通过 Papermill 缩小数据
uv run pytest tests/test_chapter_notebooks.py -v -k "06_strategy_definition"
```

## 参考文献

以下作者、书名、论文题名、年份和链接保留原README记录，便于检索；原README中的工作论文年份与正式发表年份可能不同，专题文档会按实际核读来源说明。


- **Brian Hurst et al.** A Century of Evidence on Trend-Following Investing.
- **Christoph Bergmeir et al.** (2018). [A note on the validity of cross-validation for evaluating autoregressive time series prediction](https://doi.org/10.1016/j.csda.2017.11.003). *Computational Statistics & Data Analysis*.
- **Clifford S. Asness et al.** (2013). [Value and Momentum Everywhere](https://www.jstor.org/stable/42002613). *The Journal of Finance*.
- **David H. Bailey and Marcos Lopez de Prado** (2014). [The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality](https://doi.org/10.2139/ssrn.2460551).
- **David H. Bailey et al.** (2015). [The Probability of Backtest Overfitting](https://doi.org/10.2139/ssrn.2326253).
- **Giuseppe A. Paleologo** (2025). The Elements of Quantitative Investing. *John Wiley & Sons*.
- **Kent Daniel and Tobias J. Moskowitz** (2016). [Momentum crashes](https://doi.org/10.1016/j.jfineco.2015.12.002). *Journal of Financial Economics*.
- **Marcos Lopez de Prado** (2018). Advances in Financial Machine Learning. *John Wiley & Sons*.
- **Narasimhan Jegadeesh and Sheridan Titman** (1993). [Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency](https://doi.org/10.1111/j.1540-6261.1993.tb04702.x). *The Journal of Finance*.
- **R. David McLean and Jeffrey Pontiff** (2016). [Does Academic Research Destroy Stock Return Predictability?](https://doi.org/10.1111/jofi.12365). *Journal of Finance*.
- **Ron Kohavi** (1995). A study of cross-validation and bootstrap for accuracy estimation and model selection. *Morgan Kaufmann Publishers Inc.*.
- **Stephen Bates et al.** (2021). [Cross-validation: what does it estimate and how well does it do it?](https://doi.org/10.1080/01621459.2023.2197686).
- **Tobias J. Moskowitz et al.** (2011). [Time Series Momentum](https://doi.org/10.2139/ssrn.2089463).