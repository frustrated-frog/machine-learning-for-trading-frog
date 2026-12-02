来源：`16_strategy_simulation/07_engine_divergence_anatomy.ipynb`；英文基准 Git `fe70d7e1357061d5192389e20cb095ed89dc75e0`；当前核读 Git `c842543381feadec9455550168eb8c296756848c`；日期 2026-12-01。两版本本篇原文件逐字节相同。 [打开源Notebook](/Users/machengqian/code/machine-learning-for-trading-frog/16_strategy_simulation/07_engine_divergence_anatomy.ipynb)。本文仅静态读取源码与已保存输出，没有执行 Notebook、加载器、训练或回测，没有安装依赖或下载数据集；全部保存结果均未在本地重新验证。

# 保存输出原文证据

这是静态提取，不是重新运行。text/plain与text/markdown可能同属一次display，分别保留以便核对；PNG单独保存，未打印base64。

## cell 4 · `d416a4a0` · output 0 · stream

```text
Case Study: etfs
Label: fwd_ret_21d (pre-computed linear validation predictions)
Signal universe: 99 assets, 1995 signal dates
Cost: 10 bps (0.0010)
Period: 2015-12-28 to 2023-11-29

```

## cell 11 · `4cce1d9b` · output 0 · stream

```text
Comparison universe: 99 assets
Excluded late starters: XLC
Executable window: 2015-12-28 to 2023-11-29
All-equal dates using the full universe: 0
Cutoff ties resolved by symbol: 0
Baseline allocation range: 1.000000 to 1.000000

```

## cell 17 · `65d515ad` · output 0 · stream

```text
Controlled reference:
  Final Value:  $1,348,643
  Total Return: 34.86%
  Sharpe:       0.285
  Max Drawdown: 45.75%
  Trades:       38,988

```

## cell 19 · `39820b27` · output 0 · text/plain

```text
shape: (2, 7)
┌────────────────────────┬─────────────┬────────────┬────────┬────────────┬────────┬────────────┐
│ config                 ┆ final_value ┆ return_pct ┆ sharpe ┆ max_dd_pct ┆ trades ┆ commission │
│ ---                    ┆ ---         ┆ ---        ┆ ---    ┆ ---        ┆ ---    ┆ ---        │
│ str                    ┆ i64         ┆ f64        ┆ f64    ┆ f64        ┆ i64    ┆ i64        │
╞════════════════════════╪═════════════╪════════════╪════════╪════════════╪════════╪════════════╡
│ Fractional (reference) ┆ 1348643     ┆ 34.86      ┆ 0.285  ┆ 45.75      ┆ 38988  ┆ 451345     │
│ Whole shares           ┆ 1328738     ┆ 32.87      ┆ 0.276  ┆ 46.8       ┆ 37807  ┆ 464545     │
└────────────────────────┴─────────────┴────────────┴────────┴────────────┴────────┴────────────┘
```

## cell 22 · `f02eb212` · output 0 · text/plain

```text
<Figure size 583.3x500 with 2 Axes>
```

## cell 22 · `f02eb212` · output 1 · stream

```text

Final value difference: $19,905 (1.476%)
Trade count: 38,988 vs 37,807 (delta: 1,181)

```

## cell 24 · `ff088f26` · output 0 · text/plain

```text
shape: (4, 7)
┌───────────────────────────┬─────────────┬────────────┬────────┬────────────┬────────┬────────────┐
│ config                    ┆ final_value ┆ return_pct ┆ sharpe ┆ max_dd_pct ┆ trades ┆ commission │
│ ---                       ┆ ---         ┆ ---        ┆ ---    ┆ ---        ┆ ---    ┆ ---        │
│ str                       ┆ i64         ┆ f64        ┆ f64    ┆ f64        ┆ i64    ┆ i64        │
╞═══════════════════════════╪═════════════╪════════════╪════════╪════════════╪════════╪════════════╡
│ Fractional, EXIT_FIRST    ┆ 1348643     ┆ 34.86      ┆ 0.285  ┆ 45.75      ┆ 38988  ┆ 451345     │
│ (refere…                  ┆             ┆            ┆        ┆            ┆        ┆            │
│ Fractional, FIFO          ┆ 1348643     ┆ 34.86      ┆ 0.285  ┆ 45.75      ┆ 38988  ┆ 451345     │
│ Whole shares, EXIT_FIRST  ┆ 1328738     ┆ 32.87      ┆ 0.276  ┆ 46.8       ┆ 37807  ┆ 464545     │
│ Whole shares, FIFO        ┆ 1328738     ┆ 32.87      ┆ 0.276  ┆ 46.8       ┆ 37807  ┆ 464545     │
└───────────────────────────┴─────────────┴────────────┴────────┴────────────┴────────┴────────────┘
```

## cell 25 · `c2a66e40` · output 0 · stream

```text
Fractional:   EXIT_FIRST minus FIFO = $0 (0.00 bps)
Whole shares: EXIT_FIRST minus FIFO = $0 (0.00 bps)
Trades, fractional:   38,988 vs 38,988
Trades, whole shares: 37,807 vs 37,807

```

## cell 28 · `c43d4564` · output 0 · stream

```text
Target allocation: baseline=1.000-1.000, headroom=0.998-0.998, active-weight ratio=0.998

```

## cell 28 · `c43d4564` · output 1 · text/plain

```text
shape: (2, 7)
┌─────────────────────┬─────────────┬────────────┬────────┬────────────┬────────┬────────────┐
│ config              ┆ final_value ┆ return_pct ┆ sharpe ┆ max_dd_pct ┆ trades ┆ commission │
│ ---                 ┆ ---         ┆ ---        ┆ ---    ┆ ---        ┆ ---    ┆ ---        │
│ str                 ┆ i64         ┆ f64        ┆ f64    ┆ f64        ┆ i64    ┆ i64        │
╞═════════════════════╪═════════════╪════════════╪════════╪════════════╪════════╪════════════╡
│ Full allocation     ┆ 1348643     ┆ 34.86      ┆ 0.285  ┆ 45.75      ┆ 38988  ┆ 451345     │
│ (baseline)          ┆             ┆            ┆        ┆            ┆        ┆            │
│ Headroom multiplier ┆ 1350719     ┆ 35.07      ┆ 0.286  ┆ 46.01      ┆ 40530  ┆ 466362     │
│ (0.998)             ┆             ┆            ┆        ┆            ┆        ┆            │
└─────────────────────┴─────────────┴────────────┴────────┴────────────┴────────┴────────────┘
```

## cell 29 · `a9589a0a` · output 0 · text/plain

```text
<Figure size 583.3x260 with 1 Axes>
```

## cell 29 · `a9589a0a` · output 1 · stream

```text

Final value difference: $-2,076 (-0.154%)

```

## cell 34 · `93411043` · output 0 · text/plain

```text
shape: (4, 7)
┌──────────────────────┬─────────────┬────────────┬────────┬────────────┬────────┬────────────┐
│ config               ┆ final_value ┆ return_pct ┆ sharpe ┆ max_dd_pct ┆ trades ┆ commission │
│ ---                  ┆ ---         ┆ ---        ┆ ---    ┆ ---        ┆ ---    ┆ ---        │
│ str                  ┆ i64         ┆ f64        ┆ f64    ┆ f64        ┆ i64    ┆ i64        │
╞══════════════════════╪═════════════╪════════════╪════════╪════════════╪════════╪════════════╡
│ controlled reference ┆ 1348643     ┆ 34.86      ┆ 0.285  ┆ 45.75      ┆ 38988  ┆ 451345     │
│ backtrader profile   ┆ 1325087     ┆ 32.51      ┆ 0.274  ┆ 46.81      ┆ 38480  ┆ 464014     │
│ vectorbt profile     ┆ 1236718     ┆ 23.8       ┆ 0.234  ┆ 47.88      ┆ 40066  ┆ 450645     │
│ VectorBT             ┆ 1280058     ┆ 28.13      ┆ 0.256  ┆ 44.22      ┆ 37348  ┆ 404377     │
└──────────────────────┴─────────────┴────────────┴────────┴────────────┴────────┴────────────┘
```

## cell 35 · `18c687c2` · output 0 · stream

```text
Spread between the highest and lowest profile: 8.30% of final value

```

## cell 35 · `18c687c2` · output 1 · text/plain

```text
<Figure size 583.3x400 with 1 Axes>
```

## cell 40 · `5e0c433e` · output 0 · text/plain

```text
<Figure size 583.3x400 with 1 Axes>
```

## cell 41 · `853ffe35` · output 0 · stream

```text
Individual effects sum: +1.32%
Combined effect:        +1.75%
Interaction term:       +0.42%

```

## cell 46 · `6da889a0` · output 0 · text/plain

```text
shape: (3, 7)
┌───────────────────────────┬─────────────┬────────────┬────────┬────────────┬────────┬────────────┐
│ mode                      ┆ final_value ┆ return_pct ┆ sharpe ┆ max_dd_pct ┆ trades ┆ commission │
│ ---                       ┆ ---         ┆ ---        ┆ ---    ┆ ---        ┆ ---    ┆ ---        │
│ str                       ┆ i64         ┆ f64        ┆ f64    ┆ f64        ┆ i64    ┆ i64        │
╞═══════════════════════════╪═════════════╪════════════╪════════╪════════════╪════════╪════════════╡
│ Snapshot                  ┆ 1236566     ┆ 23.78      ┆ 0.234  ┆ 47.82      ┆ 38415  ┆ 450217     │
│ (Backtrader-style)        ┆             ┆            ┆        ┆            ┆        ┆            │
│ Incremental (live value)  ┆ 1236744     ┆ 23.8       ┆ 0.234  ┆ 47.81      ┆ 38171  ┆ 450027     │
│ Hybrid (VectorBT-style)   ┆ 1236566     ┆ 23.78      ┆ 0.234  ┆ 47.82      ┆ 38415  ┆ 450217     │
└───────────────────────────┴─────────────┴────────────┴────────┴────────────┴────────┴────────────┘
```

## cell 47 · `8358dd3e` · output 0 · stream

```text
Spread across the three rebalance modes: 1.4 bps of final value

```

## cell 49 · `5526c604` · output 0 · text/plain

```text
<Figure size 583.3x500 with 2 Axes>
```
