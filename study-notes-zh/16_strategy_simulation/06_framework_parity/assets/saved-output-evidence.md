来源：`16_strategy_simulation/06_framework_parity.ipynb`；英文基准 Git `fe70d7e1357061d5192389e20cb095ed89dc75e0`；当前核读 Git `c842543381feadec9455550168eb8c296756848c`；日期 2026-12-01。两版本本篇原文件逐字节相同。 [打开源Notebook](/Users/machengqian/code/machine-learning-for-trading-frog/16_strategy_simulation/06_framework_parity.ipynb)。本文仅静态读取源码与已保存输出，没有执行 Notebook、加载器、训练或回测，没有安装依赖或下载数据集；全部保存结果均未在本地重新验证。

# 保存输出原文证据

这是静态提取，不是重新运行。text/plain与text/markdown可能同属一次display，分别保留以便核对；PNG单独保存，未打印base64。

## cell 6 · `fb48acf1` · output 0 · stream

```text
Strategy, shared by both runs
  Universe: 10 US-listed ETFs
  Lookback window: 126 sessions
  Positions held in a risk-on month: 3, equally weighted
  Risk-on while the 10Y-2Y spread exceeds: 0.50%
  Sample: 2010-01-01 through 2024-01-01
Cost per dollar traded, matched between the two runs
  Sequential engine: 5 bps commission
                   + 5 bps slippage
  Array arithmetic:   10 bps on turnover

```

## cell 10 · `4ea92b69` · output 0 · stream

```text
Panel: 3,522 sessions x 10 ETFs
First session: 2010-01-04
Last session:  2023-12-29

```

## cell 11 · `193acb5a` · output 0 · stream

```text
Yield-curve observations available: 9,495
Risk-on share of ETF sessions: 70.8%

```

## cell 16 · `bd844a11` · output 0 · stream

```text
Array arithmetic, ending equity: $311,409
Turnover charged over the sample: 67.7x portfolio value

```

## cell 21 · `17aeee3b` · output 0 · stream

```text
Sequential account, ending equity: $286,320
Fills: 6,518
Closed, reduced or still-open positions: 3,258

```

## cell 27 · `c24c82c0` · output 0 · text/plain

```text
shape: (6, 4)
┌──────────────────┬─────────────┬───────────────┬────────────────────┐
│ metric           ┆ array_based ┆ ml4t_backtest ┆ array_minus_engine │
│ ---              ┆ ---         ┆ ---           ┆ ---                │
│ str              ┆ f64         ┆ f64           ┆ f64                │
╞══════════════════╪═════════════╪═══════════════╪════════════════════╡
│ Total Return (%) ┆ 211.409325  ┆ 186.319587    ┆ 25.089738          │
│ CAGR (%)         ┆ 8.469597    ┆ 7.819445      ┆ 0.650152           │
│ Volatility (%)   ┆ 11.335744   ┆ 11.335295     ┆ 0.000449           │
│ Sharpe           ┆ 0.774088    ┆ 0.721063      ┆ 0.053025           │
│ Sortino          ┆ 1.085063    ┆ 1.008429      ┆ 0.076634           │
│ Max Drawdown (%) ┆ -32.012488  ┆ -31.548045    ┆ -0.464443          │
└──────────────────┴─────────────┴───────────────┴────────────────────┘
```

## cell 28 · `7b187ba9` · output 0 · stream

```text
Common daily returns compared: 3,521
Correlation between the two return series: 0.9971
Total return, relative difference: 11.9%
Ending equity, array minus sequential: $25,090

```

## cell 34 · `d23ae735` · output 0 · stream

```text
Sessions in the panel:                  3,522
Dates the weight matrix changes:        78
Rebalances the engine attempted:        3,522
Of those, ones that produced a trade:   2,911
Fills:                                  6,518
Turnover charged on the array side:     67.7x portfolio value

```
