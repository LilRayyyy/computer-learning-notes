# 集成Dataloader

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

经过预处理的datasets.Dataset对象可以直接与PyTorch的DataLoader集成使用。虽然它并非继承自torch.utils.data.Dataset类，但由于实现了__len__()和__getitem__()这两个核心接口，因此能够被DataLoader正确识别并进行批量迭代。

在使用前，需要通过.set_format()方法将指定字段转换为张量格式以适配模型输入。典型配置如下：

train_dataset.set_format(

type="torch", # 指定输出为PyTorch张量

columns=["input_ids", "attention_mask", "label"] # 需要转换的字段

)

需要注意的是：

该方法仅改变通过__getitem__()（即dataset[i]）访问样本时的返回格式，不会修改底层数据存储

通过columns指定的字段会在访问时自动转换为torch.Tensor类型

#### 未通过columns指定的字段在访问时将被自动过滤

完成格式设置后，即可创建标准的DataLoader实例：

from torch.utils.data import DataLoader

# 训练集DataLoader

train_dataloader = DataLoader(train_dataset, batch_size=32, shuffle=True)

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
