来源：`16_strategy_simulation/05_stateful_strategies.ipynb`；英文基准 Git `fe70d7e1357061d5192389e20cb095ed89dc75e0`；当前核读 Git `c842543381feadec9455550168eb8c296756848c`；日期 2026-12-01。两版本本篇原文件逐字节相同。 [打开源Notebook](/Users/machengqian/code/machine-learning-for-trading-frog/16_strategy_simulation/05_stateful_strategies.ipynb)。本文仅静态读取源码与已保存输出，没有执行 Notebook、加载器、训练或回测，没有安装依赖或下载数据集；全部保存结果均未在本地重新验证。

# 保存输出原文证据

这是静态提取，不是重新运行。text/plain与text/markdown可能同属一次display，分别保留以便核对；PNG单独保存，未打印base64。

## cell 21 · `85cc855e` · output 0 · text/plain

```text
shape: (5, 2)
┌──────────────────┬───────────┐
│ metric           ┆ value     │
│ ---              ┆ ---       │
│ str              ┆ f64       │
╞══════════════════╪═══════════╡
│ Total return (%) ┆ -0.552918 │
│ Sharpe ratio     ┆ -0.414066 │
│ Max drawdown (%) ┆ 1.53411   │
│ Total trades     ┆ 10.0      │
│ Win rate (%)     ┆ 20.0      │
└──────────────────┴───────────┘
```

## cell 25 · `7ffe4d66` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 25 · `7ffe4d66` · output 0 · text/markdown

```text
The rule changes its target on **7 of 11 entry submissions**. Targets range from **2.0% to 10.0%** and average **4.9%**, compared with the 10% base.
```

## cell 29 · `cc823dd4` · output 0 · text/plain

```text
shape: (4, 3)
┌──────────────────┬────────────────┬─────────────┐
│ metric           ┆ adaptive_kelly ┆ fixed_10pct │
│ ---              ┆ ---            ┆ ---         │
│ str              ┆ f64            ┆ f64         │
╞══════════════════╪════════════════╪═════════════╡
│ Total return (%) ┆ -0.552918      ┆ 0.670566    │
│ Sharpe ratio     ┆ -0.414066      ┆ 0.300955    │
│ Max drawdown (%) ┆ 1.53411        ┆ 1.53411     │
│ Total trades     ┆ 10.0           ┆ 10.0        │
└──────────────────┴────────────────┴─────────────┘
```

## cell 30 · `d9a466bc` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 30 · `d9a466bc` · output 0 · text/markdown

```text
**Fixed 10% sizing** has the higher full-sample return: **-0.55%** for adaptive sizing versus **0.67%** for the fixed rule. Both use the same signals and complete **10 closed trades**, so the comparison isolates the recursive sizing decisions in this sample.
```

## cell 50 · `16ae8b8e` · output 0 · text/plain

```text
shape: (4, 2)
┌──────────────────┬───────────┐
│ metric           ┆ value     │
│ ---              ┆ ---       │
│ str              ┆ f64       │
╞══════════════════╪═══════════╡
│ Total return (%) ┆ -5.841236 │
│ Sharpe ratio     ┆ -1.468252 │
│ Max drawdown (%) ┆ 6.571455  │
│ Total trades     ┆ 32.0      │
└──────────────────┴───────────┘
```

## cell 52 · `10db34f4` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 52 · `10db34f4` · output 0 · text/markdown

```text
XLF and KRE daily returns have **0.80 correlation** in this sample, yet the staged rule returns **-5.84%**. It establishes **17 pairs**, submits exits for **16**, and records **0 failed hedges**. Each engine trade is one asset leg, so the raw closed-trade count is not a count of completed pairs. The simulation ends in the **paired** pair state.
```

## cell 70 · `e2639ce1` · output 0 · text/plain

```text
shape: (4, 3)
┌──────────────────┬──────────────┬─────────────┐
│ metric           ┆ with_breaker ┆ unprotected │
│ ---              ┆ ---          ┆ ---         │
│ str              ┆ f64          ┆ f64         │
╞══════════════════╪══════════════╪═════════════╡
│ Total return (%) ┆ -2.428605    ┆ 8.555342    │
│ Sharpe ratio     ┆ -0.246518    ┆ 0.739241    │
│ Max drawdown (%) ┆ 7.190078     ┆ 7.190078    │
│ Total trades     ┆ 7.0          ┆ 21.0        │
└──────────────────┴──────────────┴─────────────┘
```

## cell 71 · `a6ccd819` · output 0 · text/plain

```text
<IPython.core.display.Markdown object>
```

## cell 71 · `a6ccd819` · output 0 · text/markdown

```text
The breaker completes **7 closed trades**, versus **21** for the unprotected rule, a **67% reduction**. It blocks new entries on **345 bars** after the drawdown reaches the 6% halt threshold. Maximum drawdown is **7.19%** with the breaker and **7.19%** without it because the first crash leg occurs while the protected strategy already holds a position.
```
