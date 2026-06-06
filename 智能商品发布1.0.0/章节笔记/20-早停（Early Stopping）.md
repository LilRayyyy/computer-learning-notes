# 早停（Early Stopping）

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

早停（Early Stopping） 是一种防止模型过拟合的技术。当模型在验证集上的损失停止下降，且持续若干个epoch没有改进时，训练将会提前终止，并保存当前最佳模型，从而避免过度训练。

完整代码如下：

# src/runner/train.py

import time

import torch

from torch import nn

from torch.utils.tensorboard import SummaryWriter

from tqdm import tqdm

from configuration import config

from model.classifier import BertTitleClassifier

from preprocess.dataset import get_dataloader, DataType

# 提前终止训练的工具类（EarlyStopping）

class EarlyStopping:

def __init__(self, patience=2, path=None):

#### """

初始化早停机制。

:param patience: 容忍验证集 loss 连续几轮不下降（超过即停止）

#### :param path: 模型保存路径

#### """

self.patience = patience # 允许的“无改进”轮数

self.counter = 0 # 当前连续“无改进”轮数计数器

self.best_score = None # 当前最佳得分（验证 loss 的负数）

self.early_stop = False # 是否触发早停

self.path = path # 最佳模型保存路径

def __call__(self, val_loss, model):

#### """

每轮验证后调用，判断是否早停

#### """

score = -val_loss # 损失越小越好，取负值用于比较

if self.best_score is None or score > self.best_score:

# 当前是最优模型，更新并保存

self.best_score = score

self.counter = 0

self.save_model(model)

else:

# 模型未提升，计数器加 1

self.counter += 1

if self.counter >= self.patience:

self.early_stop = True

def save_model(self, model):

#### """保存当前模型权重"""

torch.save(model.state_dict(), self.path)

def run_one_epoch(model, dataloader, device, loss_fn, optimizer=None, is_train=True):

#### """

执行一次训练轮次（epoch），同时支持训练和验证模式

#### :param model: 当前模型

:param dataloader: 数据加载器（训练或验证数据）

:param device: 设备（CPU/GPU）

:param optimizer: 优化器（训练时需要）

#### :param loss_fn: 损失函数

:param is_train: 是否为训练模式（训练时会进行反向传播和优化）

#### :return: 平均损失

#### """

#### epoch_loss = 0

model.train() if is_train else model.eval() # 切换模式（训练或评估）

# 使用 no_grad 来禁用梯度计算，节省内存和计算

with torch.set_grad_enabled(is_train):

for batch in tqdm(dataloader, desc="训练" if is_train else "验证"):

# 数据移至设备

input_ids = batch['input_ids'].to(device)

attention_mask = batch['attention_mask'].to(device)

labels = batch['label'].to(device)

# 前向传播

outputs = model(input_ids, attention_mask)

loss = loss_fn(outputs, labels)

# 如果是训练模式，执行反向传播

#### if is_train:

optimizer.zero_grad() # 清空梯度

loss.backward() # 反向传播

optimizer.step() # 更新优化器

epoch_loss += loss.item() # 累积损失

return epoch_loss / len(dataloader) # 返回平均损失

def train():

#### """

模型训练主函数：

#### - 初始化模型和优化器

#### - 执行多轮训练与验证

#### - 使用 EarlyStopping 保存最佳模型

#### - 写入 TensorBoard 日志

#### """

# 设置训练设备

device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

print(f'设备: {device}')

# 设置 TensorBoard 日志目录

log_dir = config.LOGS_DIR / time.strftime("%Y%m%d-%H%M%S")

writer = SummaryWriter(log_dir=log_dir)

# 初始化模型（不冻结 BERT 参数）

model = BertTitleClassifier(freeze_bert=False).to(device)

# 加载训练和验证数据

train_loader = get_dataloader(DataType.TRAIN)

valid_loader = get_dataloader(DataType.VALID)

# 设置损失函数与优化器

loss_fn = nn.CrossEntropyLoss()

optimizer = torch.optim.Adam(model.parameters(), lr=config.LEARNING_RATE)

# 初始化早停机制，指定模型保存位置

early_stopping = EarlyStopping(

patience=2,

path=config.MODELS_DIR / 'model.pt'

)

# 训练过程

for epoch in range(1, config.EPOCHS + 1):

print(f'========== Epoch {epoch} ==========')

# 训练阶段

train_loss = run_one_epoch(model, train_loader, device, loss_fn, optimizer, is_train=True)

# 验证阶段

valid_loss = run_one_epoch(model, valid_loader, device, loss_fn, is_train=False)

# 打印训练与验证信息

print(f"训练集loss: {train_loss:.4f}")

print(f"验证集loss: {valid_loss:.4f}")

# 记录日志

writer.add_scalar('Loss/train', train_loss, epoch)

writer.add_scalar('Loss/valid', valid_loss, epoch)

# 检查早停条件

early_stopping(valid_loss, model)

if early_stopping.early_stop:

print("早停机制触发，训练终止。")

#### break

# 关闭日志记录器

writer.close()

训练效果如下图所示：

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
