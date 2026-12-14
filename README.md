# 天池工业蒸汽量预测

用工业生产中的 38 个匿名特征（`V0` 至 `V37`）预测连续目标 `target`。项目按建模流程组织为七份中文 Jupyter 笔记本，可从数据探索一路读到模型融合。

| 阶段 | 笔记本 |
| --- | --- |
| 理解任务与输入数据 | [01 赛题分析](./01赛题分析.ipynb) |
| 观察分布与特征关系 | [02 数据探索](./02数据探索.ipynb) |
| 构造和处理特征 | [03 特征工程](./03特征工程.ipynb) |
| 训练回归模型 | [04 模型训练](./04模型训练.ipynb) |
| 比较和验证模型 | [05 模型验证](./05模型验证.ipynb) |
| 改进特征 | [06 特征优化](./06%20特征优化.ipynb) |
| 比较单模型、预测平均与 stacking | [07 模型融合](./07%20模型融合.ipynb) |

## 本地运行

克隆仓库，在仓库根目录创建并激活 Python 虚拟环境，然后启动 Jupyter：

```shell
python -m pip install jupyterlab numpy pandas scipy matplotlib seaborn scikit-learn statsmodels lightgbm xgboost mlxtend
python -m jupyterlab
```

选择该环境作为内核，按顺序运行所选笔记本中的单元格。训练数据 [`zhengqi_train.txt`](./zhengqi_train.txt) 和测试数据 [`zhengqi_test.txt`](./zhengqi_test.txt) 均为制表符分隔文件，只有训练集包含 `target`。运行时保留它们与笔记本的相对位置；数据使用和再分发请遵守原赛事规则。

## 如何解读结果

回归模型应在相同的验证样本上比较均方误差（MSE），越低越好。[异常点诊断图](./outliers.png) 展示了预测值与真实值、残差以及标准化残差的分布。无标签测试集上的预测本身不能用来计算 MSE。

当前 stacking 示例有两个解读限制：循环只保留了最后一个基模型的预测列；元模型早停监控的也是训练数据。因此其输出适合用来理解预测流程，不应当作独立验证成绩。
