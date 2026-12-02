> 原始文件：[14_latent_factors/06_conditional_autoencoder.ipynb](/Users/machengqian/code/machine-learning-for-trading-frog/14_latent_factors/06_conditional_autoencoder.ipynb)；配套源码：[.py](/Users/machengqian/code/machine-learning-for-trading-frog/14_latent_factors/06_conditional_autoencoder.py)。
> 当前核读 Git：`c842543381feadec9455550168eb8c296756848c`；英文基线 Git：`fe70d7e1357061d5192389e20cb095ed89dc75e0`。原Notebook与英文基线逐字节一致，SHA256见[来源清单](source-manifest.json)。
> 整理日期：2026-12-01。严格静态阅读；未执行Notebook、加载数据、训练、回测或安装依赖。保存结果均**未在本地重新验证**。cell从0编号，id保留原本稳定标识。

# 原Notebook保存的文本输出

静态提取，未重新运行验证。

## Cell 4 · f3593b1f · output 0

Device=cuda, stocks=500, factors=5, epochs=200, ensemble=5


## Cell 8 · ea7f4c11 · output 0

Training-defined universe: 500 stocks


## Cell 13 · dd9aecf0 · output 0

train: observations=1,294,240, dates=2825, symbols=499, return standard deviation=0.02408
valid: observations=57,125, dates=129, symbols=460, return standard deviation=0.01577
test: observations=52,864, dates=123, symbols=453, return standard deviation=0.01844
Training return clip: [-0.1525, 0.1704]


## Cell 16 · efb2b54c · output 0

train managed portfolios: (2825, 7)
valid managed portfolios: (129, 7)
test managed portfolios: (123, 7)


## Cell 33 · fe85fe1d · output 0

member=1 epoch= 20 train=0.000341 valid=0.000201 elapsed=8.2s


## Cell 33 · fe85fe1d · output 1

member=1 epoch= 40 train=0.000331 valid=0.000199 elapsed=16.1s


## Cell 33 · fe85fe1d · output 2

member=1 epoch= 60 train=0.000327 valid=0.000199 elapsed=21.9s


## Cell 33 · fe85fe1d · output 3

member=1 epoch= 80 train=0.000325 valid=0.000199 elapsed=25.7s


## Cell 33 · fe85fe1d · output 4

member=1 epoch=100 train=0.000324 valid=0.000199 elapsed=28.7s


## Cell 33 · fe85fe1d · output 5

member=1 best_epoch=72 best_valid_mse=0.000199


## Cell 33 · fe85fe1d · output 6

member=2 epoch= 20 train=0.000345 valid=0.000203 elapsed=2.8s


## Cell 33 · fe85fe1d · output 7

member=2 epoch= 40 train=0.000332 valid=0.000200 elapsed=5.6s


## Cell 33 · fe85fe1d · output 8

member=2 epoch= 60 train=0.000327 valid=0.000200 elapsed=8.4s


## Cell 33 · fe85fe1d · output 9

member=2 epoch= 80 train=0.000325 valid=0.000199 elapsed=11.2s


## Cell 33 · fe85fe1d · output 10

member=2 epoch=100 train=0.000325 valid=0.000200 elapsed=13.9s


## Cell 33 · fe85fe1d · output 11

member=2 epoch=120 train=0.000324 valid=0.000200 elapsed=16.6s


## Cell 33 · fe85fe1d · output 12

member=2 epoch=140 train=0.000324 valid=0.000199 elapsed=19.4s


## Cell 33 · fe85fe1d · output 13

member=2 epoch=160 train=0.000323 valid=0.000199 elapsed=22.1s


## Cell 33 · fe85fe1d · output 14

member=2 epoch=180 train=0.000323 valid=0.000199 elapsed=24.7s


## Cell 33 · fe85fe1d · output 15

member=2 epoch=200 train=0.000323 valid=0.000200 elapsed=27.5s
member=2 best_epoch=173 best_valid_mse=0.000199


## Cell 33 · fe85fe1d · output 16

member=3 epoch= 20 train=0.000332 valid=0.000200 elapsed=2.7s


## Cell 33 · fe85fe1d · output 17

member=3 epoch= 40 train=0.000326 valid=0.000199 elapsed=5.5s


## Cell 33 · fe85fe1d · output 18

member=3 epoch= 60 train=0.000325 valid=0.000199 elapsed=8.3s


## Cell 33 · fe85fe1d · output 19

member=3 best_epoch=36 best_valid_mse=0.000199


## Cell 33 · fe85fe1d · output 20

member=4 epoch= 20 train=0.000339 valid=0.000200 elapsed=2.8s


## Cell 33 · fe85fe1d · output 21

member=4 epoch= 40 train=0.000331 valid=0.000200 elapsed=5.4s


## Cell 33 · fe85fe1d · output 22

member=4 epoch= 60 train=0.000326 valid=0.000200 elapsed=8.4s


## Cell 33 · fe85fe1d · output 23

member=4 epoch= 80 train=0.000325 valid=0.000200 elapsed=11.2s


## Cell 33 · fe85fe1d · output 24

member=4 best_epoch=64 best_valid_mse=0.000199


## Cell 33 · fe85fe1d · output 25

member=5 epoch= 20 train=0.000345 valid=0.000201 elapsed=2.7s


## Cell 33 · fe85fe1d · output 26

member=5 epoch= 40 train=0.000336 valid=0.000200 elapsed=5.4s


## Cell 33 · fe85fe1d · output 27

member=5 epoch= 60 train=0.000329 valid=0.000200 elapsed=8.5s


## Cell 33 · fe85fe1d · output 28

member=5 epoch= 80 train=0.000326 valid=0.000199 elapsed=11.4s


## Cell 33 · fe85fe1d · output 29

member=5 epoch=100 train=0.000324 valid=0.000199 elapsed=14.3s


## Cell 33 · fe85fe1d · output 30

member=5 best_epoch=72 best_valid_mse=0.000199


## Cell 35 · 99ce3a61 · output 0

<Figure size 583.3x340 with 1 Axes>

## Cell 38 · 1faa59c3 · output 0

Forward panel: observations=52,431, decision_dates=122, horizon=1 trading day


## Cell 53 · ff988cc6 · output 0

Expanding mean: MSE ratio=0.99968, IC=-0.0058 [-0.0263, 0.0148], HAC p=0.579
AR(1): MSE ratio=1.00034, IC=0.0089 [-0.0229, 0.0407], HAC p=0.581


## Cell 53 · ff988cc6 · output 1

EWMA: MSE ratio=1.00183, IC=0.0116 [-0.0130, 0.0362], HAC p=0.352


## Cell 54 · db65445c · output 0

Largest MSE-ratio deviation from the zero-return forecast: 0.18%


## Cell 54 · db65445c · output 1

<Figure size 583.3x500 with 2 Axes>

## Cell 58 · d18129b8 · output 0

Expanding-mean member IC range=[-0.0063, -0.0051], ensemble IC=-0.0058


## Cell 59 · 489eb1f6 · output 0

Representative member's loading correlations span -0.78 to 0.94


## Cell 60 · 26c17d9b · output 0

<Figure size 583.3x400 with 2 Axes>
