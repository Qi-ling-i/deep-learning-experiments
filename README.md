# 深度学习实验

内蒙古大学《深度学习》课程实验一至四代码（PyTorch）。

- 班级：电子信息科学与技术（产教融合培养）一班
- 学号：0241121856
- 姓名：王盛冉

## 目录结构

```
实验01/
  lab1.py        实验一 PyTorch 基础与梯度下降比较
  lab_utils.py
实验02/
  lab2.py        实验二 多元线性回归与逻辑回归
  lab_utils.py
实验03/
  lab3.py        实验三 全连接网络（MLP）与卷积神经网络（CNN）分类
  lab_utils.py
实验04/
  lab4.py        实验四 RNN 与 LSTM 字符级文本生成
  lab_utils.py
  corpus.txt     实验四训练语料
```

说明：各实验的 `lab_utils.py` 为课程提供的通用工具模块，未作修改。本仓库只包含代码及实验四语料，不含数据集、模型权重与运行结果。

## 环境

Python 3.14.8；torch 2.15.0+cpu、numpy、matplotlib；实验三另需 torchvision 与 scikit-learn。

## 运行示例

请在对应的实验目录下运行（例如先 `cd 实验01`）。`--out` 指定的结果目录必须事先不存在。

实验一：

```bash
python lab1.py --epochs 100 --lr 0.01 --batch-size 32 --out outputs/l1_lr001
python lab1.py --epochs 100 --lr 0.1  --batch-size 32 --out outputs/l1_lr01
python lab1.py --epochs 100 --lr 0.5  --batch-size 32 --out outputs/l1_lr05
```

实验二：

```bash
python lab2.py --task regression --epochs 30 --lr 0.01 --batch-size 32  --out outputs/l2_reg_base
python lab2.py --task binary     --epochs 30 --lr 0.1  --batch-size 32  --out outputs/l2_bin_lr
```

实验三：

```bash
python lab3.py --dataset iris    --hidden 16 --epochs 100 --lr 0.001 --out outputs/l3_iris16
python lab3.py --dataset mnist   --hidden 16 --epochs 5   --lr 0.001 --batch-size 32 --data-root ./data --download --out outputs/l3_mnist
python lab3.py --dataset cifar10 --hidden 16 --epochs 5   --lr 0.001 --batch-size 32 --data-root ./data --train-limit 5000 --out outputs/l3_cifar
```

（CIFAR-10 需先在 `./data` 准备好本地数据；`--smoke` 仅用于调试，不能代替正式实验。）

实验四：

```bash
python lab4.py --model rnn  --seq-len 24 --epochs 10 --out outputs/l4_rnn24
python lab4.py --model lstm --seq-len 24 --epochs 10 --out outputs/l4_lstm24
python lab4.py --model lstm --seq-len 48 --epochs 10 --out outputs/l4_lstm48
```
