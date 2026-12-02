来源：`16_strategy_simulation/04_single_asset_ml4t_backtest.ipynb`；英文基准 Git `fe70d7e1357061d5192389e20cb095ed89dc75e0`；当前核读 Git `c842543381feadec9455550168eb8c296756848c`；日期 2026-12-01。两版本本篇原文件逐字节相同。 [打开源Notebook](/Users/machengqian/code/machine-learning-for-trading-frog/16_strategy_simulation/04_single_asset_ml4t_backtest.ipynb)。本文仅静态读取源码与已保存输出，没有执行 Notebook、加载器、训练或回测，没有安装依赖或下载数据集；全部保存结果均未在本地重新验证。

# 保存输出原文证据

这是静态提取，不是重新运行。text/plain与text/markdown可能同属一次display，分别保留以便核对；PNG单独保存，未打印base64。

## cell 4 · `c4e7307e` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 4 · `c4e7307e` · output 0 · text/markdown

```text
The rule uses a **14-day RSI**, enters below **30**, exits above **70**, and targets **95%** exposure. Each fill pays a **0.10% fee** plus **0.05% slippage**.
```

## cell 8 · `79a0fe75` · output 0 · stream

```text
Loaded 1,461 daily bars from local crypto dataset
Date range: 2020-01-01 00:00:00 to 2023-12-31 00:00:00

```

## cell 10 · `1f6c0769` · output 0 · stream

```text
RSI Statistics (1447/1461 valid):
  Mean: 53.3
  Std:  17.8
  Min:  6.2
  Max:  99.4

```

## cell 18 · `00ed4576` · output 0 · stream

```text
Running backtest...

```

## cell 20 · `22d4192d` · output 0 · text/plain

```text
shape: (6, 2)
┌────────────────────┬──────────────┐
│ metric             ┆ value        │
│ ---                ┆ ---          │
│ str                ┆ f64          │
╞════════════════════╪══════════════╡
│ Final value ($)    ┆ 74528.292291 │
│ Total return (%)   ┆ -25.471708   │
│ Sharpe ratio       ┆ 0.089925     │
│ Max drawdown (%)   ┆ 65.912604    │
│ Closed round trips ┆ 14.0         │
│ Win rate (%)       ┆ 57.142857    │
└────────────────────┴──────────────┘
```

## cell 22 · `5ae2c8fa` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 22 · `5ae2c8fa` · output 0 · text/markdown

```text
The event-driven RSI rule finishes at **$74,528** (**-25.47%**) with a **0.09 Sharpe ratio** and **-65.91% maximum drawdown**. It completes **14 closed round trips**. These in-sample results describe the configured simulation; they do not establish a persistent mean-reversion premium.
```

## cell 24 · `78fe72a2` · output 0 · stream

```text
Saved daily returns artifact: daily_returns_calendar.parquet

```

## cell 28 · `660db63a` · output 0 · text/plain

```text
shape: (2, 2)
┌─────────────────────┬────────────┐
│ session_date        ┆ return_pct │
│ ---                 ┆ ---        │
│ datetime[μs]        ┆ f64        │
╞═════════════════════╪════════════╡
│ 2024-01-08 00:00:00 ┆ 0.0        │
│ 2024-01-09 00:00:00 ┆ 0.009      │
└─────────────────────┴────────────┘
```

## cell 31 · `d46f7d9b` · output 0 · text/plain

```text
shape: (6, 2)
┌───────────────────────┬───────────┐
│ metric                ┆ value     │
│ ---                   ┆ ---       │
│ str                   ┆ f64       │
╞═══════════════════════╪═══════════╡
│ Closed round trips    ┆ 14.0      │
│ Win rate (%)          ┆ 57.142857 │
│ Profit factor         ┆ 0.772375  │
│ Net payoff ratio      ┆ 0.761227  │
│ Average net trade (%) ┆ 0.131706  │
│ Average bars held     ┆ 44.928571 │
└───────────────────────┴───────────┘
```

## cell 33 · `3c9cab8b` · output 0 · text/plain

```text
shape: (10, 8)
┌─────────┬────────────┬────────────┬───────────┬────────────┬────────────┬────────────┬───────────┐
│ symbol  ┆ entry_time ┆ exit_time  ┆ quantity  ┆ reference_ ┆ execution_ ┆ pnl        ┆ pnl_perce │
│ ---     ┆ ---        ┆ ---        ┆ ---       ┆ gross_pnl  ┆ costs      ┆ ---        ┆ nt        │
│ str     ┆ datetime[μ ┆ datetime[μ ┆ f64       ┆ ---        ┆ ---        ┆ f64        ┆ ---       │
│         ┆ s]         ┆ s]         ┆           ┆ f64        ┆ f64        ┆            ┆ f64       │
╞═════════╪════════════╪════════════╪═══════════╪════════════╪════════════╪════════════╪═══════════╡
│ BTCUSDT ┆ 2020-02-27 ┆ 2020-03-27 ┆ 10.805007 ┆ -22260.475 ┆ 251.676819 ┆ -22512.152 ┆ -0.23504  │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 739        ┆            ┆ 558        ┆           │
│ BTCUSDT ┆ 2020-09-04 ┆ 2020-09-20 ┆ 7.258936  ┆ 6763.87696 ┆ 230.989767 ┆ 6532.8872  ┆ 0.090789  │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 7          ┆            ┆            ┆           │
│ BTCUSDT ┆ 2021-01-28 ┆ 2021-02-07 ┆ 2.627287  ┆ 23295.0201 ┆ 274.40511  ┆ 23020.6150 ┆ 0.290536  │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 47         ┆            ┆ 38         ┆           │
│ BTCUSDT ┆ 2021-04-25 ┆ 2021-07-28 ┆ 2.030034  ┆ -21612.169 ┆ 272.671787 ┆ -21884.841 ┆ -0.213311 │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 77         ┆            ┆ 557        ┆           │
│ BTCUSDT ┆ 2021-09-21 ┆ 2021-10-06 ┆ 1.880202  ┆ 15856.8871 ┆ 266.473507 ┆ 15590.4136 ┆ 0.194814  │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 24         ┆            ┆ 18         ┆           │
│ BTCUSDT ┆ 2021-11-23 ┆ 2022-02-05 ┆ 1.70095   ┆ -25035.107 ┆ 249.588583 ┆ -25284.696 ┆ -0.262312 │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 762        ┆            ┆ 345        ┆           │
│ BTCUSDT ┆ 2022-02-22 ┆ 2022-03-26 ┆ 1.938256  ┆ 14157.4099 ┆ 236.296379 ┆ 13921.1135 ┆ 0.196287  │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 51         ┆            ┆ 72         ┆           │
│ BTCUSDT ┆ 2022-04-11 ┆ 2022-08-09 ┆ 2.01503   ┆ -36947.590 ┆ 199.338999 ┆ -37146.929 ┆ -0.435683 │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 867        ┆            ┆ 866        ┆           │
│ BTCUSDT ┆ 2022-08-25 ┆ 2022-10-27 ┆ 2.323803  ┆ -1386.3810 ┆ 146.795585 ┆ -1533.1766 ┆ -0.028909 │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 92         ┆            ┆ 77         ┆           │
│ BTCUSDT ┆ 2022-11-10 ┆ 2022-12-14 ┆ 3.028486  ┆ 5669.62875 ┆ 153.005821 ┆ 5516.62293 ┆ 0.116588  │
│         ┆ 00:00:00   ┆ 00:00:00   ┆           ┆ 5          ┆            ┆ 5          ┆           │
└─────────┴────────────┴────────────┴───────────┴────────────┴────────────┴────────────┴───────────┘
```

## cell 35 · `268d069a` · output 0 · text/plain

```text
shape: (3, 2)
┌──────────────────────┬───────────────┐
│ component            ┆ value_usdt    │
│ ---                  ┆ ---           │
│ str                  ┆ f64           │
╞══════════════════════╪═══════════════╡
│ Reference-price P&L  ┆ -22411.137891 │
│ Execution costs      ┆ -3060.569818  │
│ Net closed-trade P&L ┆ -25471.707709 │
└──────────────────────┴───────────────┘
```

## cell 36 · `63d98b2a` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 36 · `63d98b2a` · output 0 · text/markdown

```text
At the configured rates, a completed entry and exit costs approximately **30 bps of fixed notional** before gap and sizing effects. Across the closed trades here, the independently reconciled execution cost is **$3,061**.
```

## cell 44 · `2c57d241` · output 0 · text/plain

```text
shape: (4, 3)
┌──────────────────┬──────────────┬──────────────┐
│ metric           ┆ rsi_strategy ┆ buy_and_hold │
│ ---              ┆ ---          ┆ ---          │
│ str              ┆ f64          ┆ f64          │
╞══════════════════╪══════════════╪══════════════╡
│ Total return (%) ┆ -25.472      ┆ 463.356      │
│ Sharpe ratio     ┆ 0.09         ┆ 0.991        │
│ Max drawdown (%) ┆ 65.913       ┆ 76.254       │
│ Fill count       ┆ 28.0         ┆ 1.0          │
└──────────────────┴──────────────┴──────────────┘
```

## cell 45 · `01524d9e` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 45 · `01524d9e` · output 0 · text/markdown

```text
**Buy-and-hold** leads total return in this sample: **463.36%** for buy-and-hold versus **-25.47%** for RSI. Their Sharpe ratios are **0.99** and **0.09**; maximum drawdowns are **-76.25%** and **-65.91%**, respectively. This is an in-sample exposure comparison, not evidence that either rule will dominate out of sample.
```

## cell 51 · `d5d140b7` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 51 · `d5d140b7` · output 0 · text/markdown

```text
The closed trades have an **0.69 MFE-to-|MAE| edge ratio**. The analyzer's full-sample percentile references are **-7.78%** for adverse excursion and **4.44%** for favorable excursion, with a **0.57** ratio. These levels require separate validation before they can enter a trading rule.
```

## cell 56 · `31043ec6` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 56 · `31043ec6` · output 0 · text/markdown

```text

### 1. Sequential state is the reason to use the event loop

`DataFeed`, `Strategy`, `Engine`, and `Broker` make decisions, pending orders, fills, cash, and
positions explicit. That visibility supports path-dependent logic, but does not make unspecified
assumptions realistic.

### 2. Event ordering is part of the strategy definition

The 14-day close-derived RSI is observed after the UTC day closes. `NEXT_BAR` then fills
the queued fractional order at the next open. The target weight is converted to units at signal
time, so an overnight gap can move the realized fill-time weight.

### 3. Accounting should reconcile independently

The run completes **14 closed round trips**. Reference-price P&L less modeled
slippage and commission reconciles to closed-trade net P&L within the asserted tolerance.

### 4. Benchmarks and diagnostics need the same protocol boundary

**Buy-and-hold** leads this matched in-sample comparison. MFE/MAE levels describe the observed
trade paths; they are not validated exit rules.

**Next:** `06_framework_parity` isolates engine semantics, and `09_performance_reporting` builds the
reporting layer described in Chapter 16, Sections 16.3-16.5.

```
