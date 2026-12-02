来源：`16_strategy_simulation/03_single_asset_vectorbt.ipynb`；英文基准 Git `fe70d7e1357061d5192389e20cb095ed89dc75e0`；当前核读 Git `c842543381feadec9455550168eb8c296756848c`；日期 2026-12-01。两版本本篇原文件逐字节相同。 [打开源Notebook](/Users/machengqian/code/machine-learning-for-trading-frog/16_strategy_simulation/03_single_asset_vectorbt.ipynb)。本文仅静态读取源码与已保存输出，没有执行 Notebook、加载器、训练或回测，没有安装依赖或下载数据集；全部保存结果均未在本地重新验证。

# 保存输出原文证据

这是静态提取，不是重新运行。text/plain与text/markdown可能同属一次display，分别保留以便核对；PNG单独保存，未打印base64。

## cell 4 · `62882245` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 4 · `62882245` · output 0 · text/markdown

```text
The configured rule uses a **14-day RSI**, enters below **30**, exits above **70**, and allocates **95%** of available capital. Each fill pays a **0.10% fee** plus **0.05% slippage**.
```

## cell 8 · `57cf9cec` · output 0 · stream

```text
Loaded 1,461 daily bars for BTCUSDT from the crypto perpetuals dataset
Date range: 2020-01-01 00:00:00 to 2023-12-31 00:00:00

```

## cell 9 · `6d937c1b` · output 0 · text/plain

```text
timestamp
2020-01-01    7197.57
2020-01-02    6962.04
2020-01-03    7341.72
2020-01-04    7350.71
2020-01-05    7354.36
2020-01-06    7757.39
2020-01-07    8152.49
2020-01-08    8059.84
2020-01-09    7818.59
2020-01-10    8207.09
Name: close, dtype: float64
```

## cell 16 · `d7aa55fd` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 16 · `d7aa55fd` · output 0 · text/markdown

```text
The conditions mark **146 entry-eligible days** and **265 exit-eligible days**. Repeated signals while a position is already open do not create additional trades.
```

## cell 20 · `f2a2f82f` · output 0 · text/plain

```text
Start                         2020-01-01 00:00:00
End                           2023-12-31 00:00:00
Period                         1461 days 00:00:00
Start Value                              100000.0
End Value                             74606.13062
Total Return [%]                       -25.393869
Max Gross Exposure [%]                  96.079653
Total Fees Paid                        2038.63821
Max Drawdown [%]                        65.834276
Max Drawdown Duration           967 days 00:00:00
Total Trades                                   14
Total Closed Trades                            14
Total Open Trades                               0
Open Trade PnL                                0.0
Win Rate [%]                            57.142857
Best Trade [%]                          28.824535
Worst Trade [%]                        -43.724684
Avg Winning Trade [%]                   15.627826
Avg Losing Trade [%]                   -20.529787
Avg Winning Trade Duration       22 days 00:00:00
Avg Losing Trade Duration        75 days 12:00:00
Profit Factor                            0.772778
Expectancy                           -1813.847813
Sharpe Ratio                             0.089644
Calmar Ratio                            -0.107198
Omega Ratio                              1.022905
Sortino Ratio                            0.120828
dtype: object
```

## cell 22 · `a04c966c` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 22 · `a04c966c` · output 0 · text/markdown

```text
The configured RSI rule returns **-25.39%** with a **0.09 Sharpe ratio** in this sample. This descriptive output shows what the rule did, but does not identify a persistent mean-reversion premium or estimate out-of-sample performance.
```

## cell 24 · `6ef67787` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 24 · `6ef67787` · output 0 · text/markdown

```text
The simulation contains **14 trade records**.
```

## cell 26 · `d0046ebb` · output 0 · text/plain

```text
Start                         2020-01-01 00:00:00
End                           2023-12-31 00:00:00
Period                         1461 days 00:00:00
First Trade Start             2020-02-27 00:00:00
Last Trade End                2023-10-09 00:00:00
Coverage                        629 days 00:00:00
Overlap Coverage                  0 days 00:00:00
Total Records                                  14
Total Long Trades                              14
Total Short Trades                              0
Total Closed Trades                            14
Total Open Trades                               0
Open Trade PnL                                0.0
Win Rate [%]                            57.142857
Max Win Streak                                  4
Max Loss Streak                                 2
Best Trade [%]                          28.824535
Worst Trade [%]                        -43.724684
Avg Winning Trade [%]                   15.627826
Avg Losing Trade [%]                   -20.529787
Avg Winning Trade Duration       22 days 00:00:00
Avg Losing Trade Duration        75 days 12:00:00
Profit Factor                            0.772778
Expectancy                           -1813.847813
SQN                                     -0.376932
dtype: object
```

## cell 28 · `2d2cbb04` · output 0 · text/plain

```text
  Entry Timestamp Exit Timestamp       Size           PnL    Return
0      2020-02-27     2020-03-27  10.786684 -22473.976033 -0.236805
1      2020-09-04     2020-09-20   7.251403   6526.107144  0.088699
2      2021-01-28     2021-02-07   2.624165  22993.260592  0.288245
3      2021-04-25     2021-07-28   2.026994 -21852.061955 -0.215097
4      2021-09-21     2021-10-06   1.878196  15573.782817  0.192619
5      2021-11-23     2022-02-05   1.698742 -25251.873249 -0.264049
6      2022-02-22     2022-03-26   1.936712  13910.021482  0.194090
7      2022-04-11     2022-08-09   2.012959 -37108.758709 -0.437247
8      2022-08-25     2022-10-27   2.323869  -1533.219678 -0.030880
9      2022-11-10     2022-12-14   3.028723   5517.054209  0.114471
```

## cell 36 · `fe47f11a` · output 0 · text/plain

```text
shape: (6, 3)
┌──────────────────┬──────────────┬────────────┐
│ metric           ┆ RSI Strategy ┆ Buy & Hold │
│ ---              ┆ ---          ┆ ---        │
│ str              ┆ f64          ┆ f64        │
╞══════════════════╪══════════════╪════════════╡
│ Total Return (%) ┆ -25.394      ┆ 463.293    │
│ Sharpe Ratio     ┆ 0.09         ┆ 0.991      │
│ Max Drawdown (%) ┆ -65.834      ┆ -76.242    │
│ Total Trades     ┆ 14.0         ┆ 1.0        │
│ Sortino Ratio    ┆ 0.121        ┆ 1.432      │
│ Calmar Ratio     ┆ -0.107       ┆ 0.708      │
└──────────────────┴──────────────┴────────────┘
```

## cell 38 · `22bce469` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 38 · `22bce469` · output 0 · text/markdown

```text
**Buy-and-hold** leads total return in this sample: **463.29%** for buy-and-hold versus **-25.39%** for RSI. Their Sharpe ratios are **0.99** and **0.09**; maximum drawdowns are **-76.24%** and **-65.83%**, respectively. This is an in-sample exposure comparison, not evidence that either rule will dominate out of sample.
```

## cell 45 · `7fa44c89` · output 0 · text/plain

```text
shape: (10, 7)
┌────────┬───────┬───────┬──────────────┬──────────┬────────────┬────────┐
│ window ┆ lower ┆ upper ┆ total_return ┆ sharpe   ┆ max_dd     ┆ trades │
│ ---    ┆ ---   ┆ ---   ┆ ---          ┆ ---      ┆ ---        ┆ ---    │
│ i64    ┆ i64   ┆ i64   ┆ f64          ┆ f64      ┆ f64        ┆ i64    │
╞════════╪═══════╪═══════╪══════════════╪══════════╪════════════╪════════╡
│ 21     ┆ 20    ┆ 75    ┆ 199.753511   ┆ 1.238788 ┆ -16.265038 ┆ 3      │
│ 21     ┆ 25    ┆ 75    ┆ 346.173681   ┆ 1.207064 ┆ -33.927461 ┆ 6      │
│ 21     ┆ 20    ┆ 70    ┆ 124.773413   ┆ 1.173832 ┆ -12.371516 ┆ 3      │
│ 21     ┆ 25    ┆ 65    ┆ 210.150168   ┆ 1.158807 ┆ -25.318625 ┆ 7      │
│ 21     ┆ 25    ┆ 70    ┆ 197.055317   ┆ 1.001348 ┆ -33.927461 ┆ 6      │
│ 7      ┆ 20    ┆ 65    ┆ 233.96246    ┆ 0.982065 ┆ -43.578658 ┆ 39     │
│ 21     ┆ 20    ┆ 65    ┆ 78.715209    ┆ 0.927068 ┆ -12.371516 ┆ 3      │
│ 14     ┆ 20    ┆ 80    ┆ 174.589814   ┆ 0.865415 ┆ -33.794705 ┆ 7      │
│ 7      ┆ 20    ┆ 75    ┆ 197.358805   ┆ 0.84468  ┆ -45.580383 ┆ 33     │
│ 21     ┆ 25    ┆ 80    ┆ 181.65981    ┆ 0.805587 ┆ -64.13949  ┆ 4      │
└────────┴───────┴───────┴──────────────┴──────────┴────────────┴────────┘
```

## cell 50 · `29e5e0d2` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 50 · `29e5e0d2` · output 0 · text/markdown

```text
The highest-Sharpe grid row reaches **1.24** in sample, versus **0.09** for the configured baseline. That gap measures full-sample selection, not forecast improvement: every candidate was ranked after observing the same return path. NB 12 introduces the Deflated Sharpe Ratio for this multiple-testing problem.

Inside the window-14 surface the peak sits at 20/80 with a Sharpe of 0.87, but the whole lower-threshold-20 column spans only 0.75 to 0.87 across the four upper thresholds. The lower threshold is what moves this surface; reading the single best cell as a choice of upper threshold reads noise.
```

## cell 54 · `b17c39bb` · output 0 · text/plain

```text
shape: (21, 3)
┌───────────────────┬────────┬──────────┐
│ metric            ┆ value  ┆ unit     │
│ ---               ┆ ---    ┆ ---      │
│ str               ┆ f64    ┆ str      │
╞═══════════════════╪════════╪══════════╡
│ total_return      ┆ -25.39 ┆ %        │
│ annual_return     ┆ -7.06  ┆ %        │
│ annual_volatility ┆ 46.69  ┆ %        │
│ sharpe_ratio      ┆ 0.09   ┆ unitless │
│ sortino_ratio     ┆ 0.121  ┆ unitless │
│ …                 ┆ …      ┆ …        │
│ avg_win           ┆ 2.37   ┆ %        │
│ avg_loss          ┆ -2.24  ┆ %        │
│ alpha             ┆ -29.63 ┆ %        │
│ beta              ┆ 0.513  ┆ unitless │
│ information_ratio ┆ -1.358 ┆ unitless │
└───────────────────┴────────┴──────────┘
```
