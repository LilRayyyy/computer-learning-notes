# ndarray的属性

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 先安装numpy包

### 如果在Pycharm中加载不出来，可以通过如下命令安装

C:\Users\fuxiaofeng>conda activate python-2025-conda

(python-2025-conda) C:\Users\fuxiaofeng>conda install numpy

### ndarray属性案例

import numpy as np # 导入numpy

a = np.array([[1, 2, 3], [4, 5, 6]]) # 创建一个二维数组

print(a)

print(a.ndim) # 维度

print(a.shape) # 形状

print(a.size) # 元素个数

print(a.dtype) # 数据类型

print(a.itemsize) # 每个元素字节数大小

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
