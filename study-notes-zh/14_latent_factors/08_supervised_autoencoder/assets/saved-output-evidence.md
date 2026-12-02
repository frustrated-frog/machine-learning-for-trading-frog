> 原始文件：[14_latent_factors/08_supervised_autoencoder.ipynb](/Users/machengqian/code/machine-learning-for-trading-frog/14_latent_factors/08_supervised_autoencoder.ipynb)；配套源码：[.py](/Users/machengqian/code/machine-learning-for-trading-frog/14_latent_factors/08_supervised_autoencoder.py)。
> 当前核读 Git：`c842543381feadec9455550168eb8c296756848c`；英文基线 Git：`fe70d7e1357061d5192389e20cb095ed89dc75e0`。原Notebook与英文基线逐字节一致，SHA256见[来源清单](source-manifest.json)。
> 整理日期：2026-12-01。严格静态阅读；未执行Notebook、加载数据、训练、回测或安装依赖。保存结果均**未在本地重新验证**。cell从0编号，id保留原本稳定标识。

# 原Notebook保存的文本输出

静态提取，未重新运行验证。

## Cell 4 · 06a39eb5 · output 0

Device=cuda, stocks=300, folds=3, epochs=25


## Cell 6 · f02fa9f0 · output 0

Raw=(13275631, 14), test decisions=2017-01-30..2018-01-29, selection labels end before 2016-11-30, universe fixed before 2013-01-01


## Cell 8 · ae8c6c9c · output 0

Training-defined universe: 300 stocks


## Cell 16 · a42255f6 · output 0

Model panel=1,337,264 rows, dates=5216, symbols=300


## Cell 19 · 669fd7b0 · output 0

fold 1: train=1995-03-29..2013-07-31 (4129 dates), valid=2013-10-04..2014-11-28 (252 dates)
fold 2: train=1995-03-29..2014-10-02 (4381 dates), valid=2014-12-01..2015-11-30 (252 dates)
fold 3: train=1995-03-29..2015-10-02 (4633 dates), valid=2015-12-01..2016-11-29 (252 dates)
test embargo: 40 dates; test starts 2017-01-30


## Cell 32 · 385b4d44 · output 0

fold 1: epoch=7, mean validation AUC=0.5257


## Cell 32 · 385b4d44 · output 1

fold 2: epoch=7, mean validation AUC=0.5210


## Cell 32 · 385b4d44 · output 2

fold 3: epoch=18, mean validation AUC=0.5147
Validation completed in 363.3s


## Cell 34 · e54d9be3 · output 0

Test observations=61,784, loss=1.0223
 1-day test AUC=0.5116
 5-day test AUC=0.5182
10-day test AUC=0.5277
20-day test AUC=0.5281
40-day test AUC=0.5136


## Cell 37 · ca762605 · output 0

 1-day AUC=0.5116 [0.5069, 0.5170]
 5-day AUC=0.5182 [0.5058, 0.5260]
10-day AUC=0.5277 [0.5159, 0.5401]
20-day AUC=0.5281 [0.5134, 0.5474]
40-day AUC=0.5136 [0.4977, 0.5342]


## Cell 39 · 6b8e1af9 · output 0

<Figure size 583.3x500 with 2 Axes>

## Cell 40 · 851bdc8c · output 0

<Figure size 583.3x500 with 2 Axes>

## Cell 42 · ee96b0b6 · output 0

Reconstruction MSE across 17 characteristics: 1.06 to 1.86 (x 1e-4), ratio 1.75


## Cell 42 · ee96b0b6 · output 1

<Figure size 583.3x400 with 1 Axes>
