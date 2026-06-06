# 构建Dataset和Dataloader

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

在预处理完成后，我们将需要将数据集转换为 PyTorch 中可以使用的 Dataset 和 DataLoader，以便在训练过程中按批次加载数据。

完整代码如下：

# src/preprocess/dataset.py

from enum import StrEnum

from datasets import load_from_disk

from torch.utils.data import DataLoader

from configuration import config

# 数据类型枚举

class DataType(StrEnum):

#### TRAIN = 'train'

#### TEST = 'test'

#### VALID = 'valid'

def get_dataset(type):

dataset = load_from_disk(str(config.PROCESSED_DATA_DIR / type))

dataset.set_format('torch', columns=['input_ids', 'attention_mask', 'label']) # 设置为 torch 格式

#### return dataset

def get_dataloader(type=DataType.TRAIN):

dataset = get_dataset(type)

return DataLoader(dataset, batch_size=config.BATCH_SIZE, shuffle=True)

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
