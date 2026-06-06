# PyTorch的自动微分模块

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

训练神经网络时，PyTorch框架会根据设计好的模型构建一个计算图（computational graph），来跟踪计算是哪些数据通过哪些操作组合起来产生输出，并通过反向传播算法来根据给定参数的损失函数的梯度调整参数（模型权重）。

### 计算图的梯度计算

PyTorch具有一个内置的微分引擎torch.autograd以支持计算图的梯度自动计算。

考虑最简单的单层神经网络，具有输入x、参数w、偏置b以及损失函数：

import torch

# 输入x

x = torch.tensor(10.0)

# 目标值y

y = torch.tensor(3.0)

# 初始化权重w

w = torch.rand(1, 1, requires_grad=True)

# 初始化偏置b

b = torch.rand(1, 1, requires_grad=True)

#### z = w * x + b

# 设置损失函数

loss = torch.nn.MSELoss()

loss_value = loss(z, y)

# 反向传播

loss_value.backward()

# 打印w,b的梯度

print("w的梯度:\n", w.grad)

print("b的梯度:\n", b.grad)

该计算图中x、w、b为叶子节点，即最基础的节点。叶子节点的数据并非由计算生成，因此是整个计算图的基石，叶子节点张量不可以执行in-place操作。而最终的loss为根节点。

可通过is_leaf属性查看张量是否为叶子节点：

print(x.is_leaf) # True

print(w.is_leaf) # True

print(b.is_leaf) # True

print(z.is_leaf) # False

print(y.is_leaf) # True

print(loss_value.is_leaf) # False

自动微分的关键就是记录节点的数据与运算。数据记录在张量的data属性中，计算记录在张量的grad_fn属性中。

计算图根据搭建方式可分为静态图和动态图，PyTorch是动态图机制，在计算的过程中逐步搭建计算图，同时对每个Tensor都存储grad_fn供自动微分使用。

若设置张量参数requires_grad=True，则PyTorch会追踪所有基于该张量的操作，并在反向传播时计算其梯度。依赖于叶子节点的节点，requires_grad默认为True。当计算到根节点后，在根节点调用backward()方法即可反向传播计算计算图中所有节点的梯度。

非叶子节点的梯度在反向传播之后会被释放掉（除非设置参数retain_grad=True）。而叶子节点的梯度在反向传播之后会保留（累积）。通常需要使用optimizer.zero_grad()清零参数的梯度。

### 训练神经网络

训练神经网络时，首先应该进行前向传播、计算损失值，从而构建出计算图；进而利用反向传播自动计算梯度，再使用优化器（如SGD）更新参数。

神经网络中的一次训练迭代代码如下：

import torch

from torch import nn, optim

class Model(nn.Module):

# 初始化

def __init__(self):

# 调用父类初始化

super(Model, self).__init__()

# 全连接层

self.linear1 = nn.Linear(5, 3)

# 初始化权重

self.linear1.weight.data = torch.tensor(

[

[0.1, 0.2, 0.3],

[0.4, 0.5, 0.6],

[0.7, 0.8, 0.9],

[0.10, 1.1, 1.2],

[1.3, 1.4, 1.5],

]

).T

# 初始化偏置

self.linear1.bias.data = torch.tensor([1.0, 2.0, 3.0])

# 前向传播

def forward(self, x):

x = self.linear1(x)

#### return x

# 实例化模型

model = Model()

# 输入值

X = torch.tensor([[1, 2, 3, 4, 5], [6, 7, 8, 9, 10]], dtype=torch.float)

# 目标值

target = torch.tensor([[0, 0, 0], [0, 0, 0]], dtype=torch.float)

# 计算出输出值

output = model(X)

# 损失函数

loss = nn.MSELoss()

# 反向传播

loss(output, target).backward()

# 优化器

optimizer = optim.SGD(model.parameters(), lr=1)

# 更新参数

optimizer.step()

# 清空梯度

optimizer.zero_grad()

# 打印参数

for i in model.state_dict():

print(i)

print(model.state_dict()[i])

print()

### 从计算图中分离张量

有时我们希望将某些计算移动到计算图之外，可以使用Tensor.detach()返回一个新的变量，该变量与原变量具有相同的值，但丢失计算图中如何计算原变量的信息。换句话说，梯度不会在该变量处继续向下传播。例如：

import torch

x = torch.ones(2, 2, requires_grad=True)

#### y = x * x

# 分离y来返回一个新变量u

u = y.detach()

#### z = u * x

# 梯度不会向后流经u到x

z.sum().backward()

# 反向传播函数计算z=u*x关于x的偏导数时将u作为常数处理，而不是z=x*x*x关于x的偏导数

x.grad == u

# tensor([[True, True],

# [True, True]])

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
