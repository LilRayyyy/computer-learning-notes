# RNN

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 概述

在自然语言中，词语的顺序对于理解句子的含义至关重要。虽然词向量能够表示词语的语义，但它本身并不包含词语之间的顺序信息。

为了解决这一问题，研究者提出RNN（Recurrent Neural Network，循环神经网络）。

RNN 会逐个读取句子中的词语，并在每一步结合当前词和前面的上下文信息，不断更新对句子的理解。通过这种机制，RNN 能够持续建模上下文，从而更准确地把握句子的整体语义。因此RNN曾是序列建模领域的主流模型，被广泛应用于各类NLP任务。

说明：

随着技术的发展，RNN已经逐渐被结构更灵活、计算效率更高的Transformer 模型所取代，后者已经成为当前自然语言处理的主流方法。

尽管如此，RNN 仍然具有重要的学习价值。它所体现的“循环建模上下文”的思想，不仅为 LSTM 和 GRU 等改进模型奠定了基础，也有助于我们更好地理解 Transformer 等更复杂的架构。

### 基础结构

RNN（循环神经网络）的核心结构是一个具有循环连接的隐藏层，它以时间步（time step）为单位，依次处理输入序列中的每个 token。

在每个时间步，RNN 接收当前 token 的向量和上一个时间步的隐藏状态（即隐藏层的输出），计算并生成新的隐藏状态，并将其传递到下一时间步。

具体结构如下图所示：

其中隐藏层的计算公式为 ，计算细节如下图所示：

说明：

前面详细展示了基础 RNN 的内部结构，但 RNN还存在更复杂的结构形式。为了更清晰地展示这些结构的连接方式，接下来将使用简化的示意图来表示，省略内部细节，突出整体结构。

基础RNN的示意图如下：

### 多层结构

为了让模型捕捉更复杂的语言特征，可以将多个 RNN 层按层次堆叠起来，使不同层学习不同层次的语义信息。

这种设计的核心假设是：底层网络更容易捕捉局部模式（如词组、短语），而高层网络则能学习更抽象的语义信息（如句子主题或语境）。

多层RNN结构中，每一层的输出序列会作为下一层的输入序列，最底层RNN接收原始输入序列，顶层 RNN的输出作为最终结果用于后续任务。

### 双向结构

基础的 RNN 在每个时间步只输出一个隐藏状态，该状态仅包含来自上文的信息，而无法利用当前词之后的下文。

对于一些任务而言，这是一个明显的限制。比如在序列标注任务中，模型需要为每个 token 预测一个标签，如果只能参考前文信息，往往难以做出准确判断。

而使用双向 RNN（Bidirectional RNN），模型可以在每个时间步同时利用前文和后文的信息，从而获得更全面的上下文表示，有助于提升序列标注等任务的预测效果。

双向RNN同时使用两层 RNN：

正向 RNN：按照时间顺序（从前到后）处理序列；

反向 RNN：按照逆时间顺序（从后到前）处理序列。

每个时间步的输出，是正向和反向隐藏状态的组合（例如拼接或求和）。具体结构如下图所示：

### 多层+双向结构

多层结构和双向结构还可组合使用，每层都是一个双向RNN，如下图所示：

### API使用

PyTorch 提供了 torch.nn.RNN 模块用于构建循环神经网络（Recurrent Neural Network, RNN）。该模块支持单层或多层结构，也可通过设置参数启用双向 RNN（bidirectional），适用于处理序列建模相关任务。

### 参数说明

构造RNN层所需的参数如下：

torch.nn.RNN(

input_size,

hidden_size,

num_layers=1,

nonlinearity="tanh",

bias=True,

batch_first=False,

dropout=0.0,

bidirectional=False,

device=None,

dtype=None,

)

各参数含义如下：

| 参数名 | 类型 | 说明 |
| --- | --- | --- |
| input_size | int | 每个时间步输入特征的维度（词向量维度） |
| hidden_size | int | 隐藏状态的维度 |
| num_layers | int | RNN 层数，默认为 1 |
| nonlinearity | str | 激活函数，'tanh'（默认）或 'relu' |
| bias | bool | 是否使用偏置项，默认 True |
| batch_first | bool | 输入张量是否是 (batch, seq, feature)，默认 False 表示 (seq, batch, feature) |
| dropout | float | 除最后一层外，其余层之间的 dropout 概率 |
| bidirectional | bool | 是否为双向 RNN，默认 False |
| device | torch.device or str | 模块的初始化设备，如 'cuda', 'cpu' |
| dtype | torch.dtype | 模块初始化时的默认数据类型，如torch.float32 |

### 输入输出

示例代码如下：

rnn = torch.nn.RNN()

output, h_n = rnn(input, h_0)

输入输出内容如下：

| 输<br>入 | input | 输入序列，形状为(seq_len, batch_size, input_size)，如果 batch_first=True，则为 (batch_size, seq_len, input_size) |
| --- | --- | --- |
|  | h_0 | 可选，初始隐藏状态，形状为 (num_layers × num_directions, batch_size, hidden_size) |
| 输<br>出 | output | RNN层的输出，包含最后一层每个时间步的隐藏状态，形状为 (seq_len, batch_size, num_directions × hidden_size )，如果如果 batch_first=True，则为(batch_size, seq_len, num_directions × hidden_size ) |
|  | h_n | 最后一个时间步的隐藏状态，包含每一层的每个方向，形状为 (num_layers × num_directions, batch_size, hidden_size) |

输入输出形状如下：

#### 单层单向

#### 多层单向

#### 单层双向

#### 多层双向

### 案例实操（AI智评V1.0）

### 需求说明

本案例的目标是基于 RNN构建一个文本情感分类模型，对评论内容进行二分类判断（正面或负面）。

### 需求分析

### 数据集处理

本案例的目标对用户评论文本进行情感分类，因此需使用带有情感标签（正面/负面）的评论数据集。

数据集来源为ChineseNLPCorpus，格式CSV，具体结构如下

| cat | label | review |
| --- | --- | --- |
| 书籍 | 1 | 感谢于歌先生为大家带来这么精彩的一本好书！ |
| 书籍 | 0 | 这本书纸质不怎样，内容也不怎样。 |
| 水果 | 1 | 苹果酸甜可口，大小适中，好吃。 |
| 水果 | 0 | 不是很大，比较甜，不会回购，感觉加运费后不划算。 |

本案例只需选取数据集中的review和label字段，构造输入-输出对即可。

### 模型结构设计

模型整体由以下三个主要部分组成：

本任务采用基于循环神经网络（RNN）的语言模型结构（RNNLM）来实现文本的特征提取和分类。模型整体由以下三个主要部分组成：

嵌入层（Embedding）

将输入的词或字索引映射为稠密向量表示，便于后续神经网络处理。

循环神经网络（RNN）

用于建模输入序列的上下文信息，输出最后一个时间步的隐藏状态作为上下文表示。

输出层（Linear）

将 RNN的隐藏状态输出映射为一个标量，表示该评论为正面情感的倾向得分（经sigmod函数后，大于0.5判定为正面情感，小于等于0.5判定为负面情感）。

### 训练方案

损失函数：

使用 BCEWithLogitsLoss，结合了sigmoid激活和二分类交叉熵计算，数值稳定且适合二分类任务。

优化器：

使用Adam优化器进行参数更新，提升训练效率。

### 评估方案

模型训练完毕后，使用测试集统计正确率。

### 需求实现

### 项目结构

项目结构如下：

### 完整代码

完整代码如下：

#### 数据预处理

# process.py

import pandas as pd

from sklearn.model_selection import train_test_split

from tokenizer import JiebaTokenizer

import config

def process():

#### """

数据预处理主函数。

#### """

print("开始处理数据")

# 1. 读取原始数据文件

df = pd.read_csv(

config.RAW_DATA_DIR / 'online_shopping_10_cats.csv',

usecols=['review', 'label'],

#### encoding='utf-8'

)

# 2. 数据清洗：去除空值和空字符串

df = df.dropna()

df = df[df['review'].str.strip().ne('')]

# 3. 划分训练集和测试集

train_df, test_df = train_test_split(df, test_size=0.2, random_state=42)

# 4. 构建词表并保存

JiebaTokenizer.build_vocab(

train_df['review'].tolist(),

config.PROCESSED_DATA_DIR / 'vocab.txt'

)

# 5. 加载词表

tokenizer = JiebaTokenizer.from_vocab(config.PROCESSED_DATA_DIR / 'vocab.txt')

# 6. 编码训练集并保存

train_df['review'] = train_df['review'].apply(

lambda x: tokenizer.encode(x, seq_len=config.SEQ_LEN)

)

train_df.to_json(

config.PROCESSED_DATA_DIR / 'indexed_train.jsonl',

orient='records',

#### lines=True

)

# 7. 编码测试集并保存

test_df['review'] = test_df['review'].apply(

lambda x: tokenizer.encode(x, seq_len=config.SEQ_LEN)

)

test_df.to_json(

config.PROCESSED_DATA_DIR / 'indexed_test.jsonl',

orient='records',

#### lines=True

)

print("数据处理完成")

#### if __name__ == '__main__':

process()

#### 自定义分词器

# tokenizer.py

import jieba

from tqdm import tqdm

jieba.setLogLevel(jieba.logging.WARNING)

class JiebaTokenizer:

#### """

基于 jieba 的分词器，用于分词、编码和词表管理。

#### """

#### unk_token = '<unk>'

#### pad_token = '<pad>'

#### @staticmethod

def tokenize(sentence):

#### """

对句子进行分词。

:param sentence: 输入句子。

:return: 分词后的 token 列表。

#### """

return jieba.lcut(sentence)

#### @classmethod

def build_vocab(cls, sentences, vocab_file):

#### """

构建词表并保存到文件。

:param sentences: 句子列表。

:param vocab_file: 保存词表的文件路径。

#### """

unique_words = set()

for sentence in tqdm(sentences, desc='分词'):

# 收集所有唯一词

for word in cls.tokenize(sentence):

unique_words.add(word)

# 将 pad 和 unk 放在词表开头

vocab_list = [cls.pad_token, cls.unk_token] + list(unique_words)

# 保存词表到文件

with open(vocab_file, 'w', encoding='utf-8') as f:

#### for word in vocab_list:

f.write(word + '\n')

#### @classmethod

def from_vocab(cls, vocab_file):

#### """

从文件加载词表。

:param vocab_file: 词表文件路径。

:return: JiebaTokenizer 实例。

#### """

with open(vocab_file, 'r', encoding='utf-8') as f:

vocab_list = [line.strip() for line in f.readlines()]

return cls(vocab_list)

def __init__(self, vocab_list):

#### """

初始化 tokenizer。

:param vocab_list: 词表列表。

#### """

self.vocab_list = vocab_list

self.vocab_size = len(vocab_list)

self.word2index = {word: index for index, word in enumerate(vocab_list)}

self.index2word = {index: word for index, word in enumerate(vocab_list)}

self.unk_token_index = self.word2index[self.unk_token]

self.pad_token_index = self.word2index[self.pad_token]

def encode(self, sentence, seq_len):

#### """

将句子编码为索引列表。

:param sentence: 输入句子。

:param seq_len: 序列长度。

:return: 索引列表。

#### """

tokens = self.tokenize(sentence)

indexes = [self.word2index.get(token, self.unk_token_index) for token in tokens]

# 填充或截断

if len(indexes) >= seq_len:

return indexes[:seq_len]

else:

return indexes + [self.pad_token_index] * (seq_len - len(indexes))

#### 自定义数据集

# dataset.py

import torch

from torch.utils.data import Dataset, DataLoader

import pandas as pd

import config

class ReviewAnalyzeDataset(Dataset):

#### """

评论情感分析数据集。

#### """

def __init__(self, file_path):

#### """

初始化数据集。

:param file_path: 数据文件路径（JSONL 格式）。

#### """

# 加载 JSONL 数据到内存

self.data = pd.read_json(file_path, lines=True).to_dict(orient='records')

def __len__(self):

#### """

获取数据集样本数。

:return: 样本数量。

#### """

return len(self.data)

def __getitem__(self, index):

#### """

获取指定索引的样本。

:param index: 样本索引。

:return: (input_tensor, target_tensor)

#### """

# 构建输入和目标张量

input_tensor = torch.tensor(self.data[index]['review'], dtype=torch.long)

target_tensor = torch.tensor(self.data[index]['label'], dtype=torch.float)

return input_tensor, target_tensor

def get_dataloader(train=True):

#### """

创建数据加载器。

:param train: 是否加载训练集（True）或测试集（False）。

:return: DataLoader 实例。

#### """

file_name = 'indexed_train.jsonl' if train else 'indexed_test.jsonl'

# 创建数据集实例

dataset = ReviewAnalyzeDataset(config.PROCESSED_DATA_DIR / file_name)

# 返回 DataLoader

return DataLoader(dataset, batch_size=config.BATCH_SIZE, shuffle=True)

#### if __name__ == '__main__':

# 简单测试数据加载器

dataloader = get_dataloader()

for input_tensor, target_tensor in dataloader:

print(input_tensor.shape, target_tensor.shape)

#### break

#### 模型定义

# model.py

import torch

from torch import nn

import config

from torchinfo import summary

class ReviewAnalyzeModel(nn.Module):

#### """

评论情感分析模型，基于 LSTM。

#### """

def __init__(self, vocab_size, padding_idx):

#### """

初始化模型。

:param vocab_size: 词表大小。

:param padding_idx: padding token 的索引。

#### """

super().__init__()

# 嵌入层：将索引映射为词向量

self.embedding = nn.Embedding(

num_embeddings=vocab_size,

embedding_dim=config.EMBEDDING_DIM,

#### padding_idx=padding_idx

)

# RNN层：提取序列特征

self.rnn= nn.RNN(

input_size=config.EMBEDDING_DIM,

hidden_size=config.HIDDEN_DIM,

#### batch_first=True

)

# 线性层：映射到单输出，用于二分类

self.linear = nn.Linear(in_features=config.HIDDEN_DIM, out_features=1)

def forward(self, x):

#### """

前向传播。

:param x: 输入张量，形状 (batch_size, seq_len)。

:return: 模型输出张量，形状 (batch_size,)。

#### """

# 嵌入层处理

embed = self.embedding(x) # (batch_size, seq_len, embedding_dim)

# RNN处理序列

output, _ = self.rnn(embed) # (batch_size, seq_len, hidden_dim)

# 取最后时间步隐藏状态用于分类

result = self.linear(output[:, -1, :]).squeeze(dim=1) # (batch_size,)

#### return result

#### if __name__ == '__main__':

model = ReviewAnalyzeModel(vocab_size=1000, padding_idx=0)

# 创建 dummy 输入张量用于结构展示

dummy_input = torch.randint(

low=0,

high=1000,

size=(config.BATCH_SIZE, config.SEQ_LEN),

dtype=torch.long

)

# 打印模型结构信息

summary(model, input_data=dummy_input)

#### 模型训练

# train.py

import time

import torch

from torch.utils.tensorboard import SummaryWriter

from tqdm import tqdm

from dataset import get_dataloader

from tokenizer import JiebaTokenizer

import config

from model import ReviewAnalyzeModel

def train_one_epoch(model, dataloader, loss_function, optimizer, device):

#### """

训练一个 epoch。

:param model: 模型。

:param dataloader: 数据加载器。

:param loss_function: 损失函数。

:param optimizer: 优化器。

:param device: 设备。

:return: 平均损失。

#### """

#### total_loss = 0

model.train()

for inputs, targets in tqdm(dataloader, desc='训练'):

# 移动数据到设备

inputs, targets = inputs.to(device), targets.to(device)

optimizer.zero_grad()

# 前向传播

outputs = model(inputs)

# 计算损失

loss = loss_function(outputs, targets)

# 反向传播

loss.backward()

# 参数更新

optimizer.step()

total_loss += loss.item()

return total_loss / len(dataloader)

def train():

#### """

模型训练主函数。

#### """

device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

dataloader = get_dataloader()

tokenizer = JiebaTokenizer.from_vocab(config.PROCESSED_DATA_DIR / 'vocab.txt')

model = ReviewAnalyzeModel(

vocab_size=tokenizer.vocab_size,

padding_idx=tokenizer.pad_token_index

).to(device)

loss_function = torch.nn.BCEWithLogitsLoss()

optimizer = torch.optim.Adam(model.parameters(), lr=config.LEARNING_RATE)

writer = SummaryWriter(log_dir=config.LOG_DIR / time.strftime('%Y-%m-%d_%H-%M-%S'))

best_loss = float('inf')

for epoch in range(1, config.EPOCHS + 1):

print(f'========== Epoch: {epoch} ==========')

avg_loss = train_one_epoch(model, dataloader, loss_function, optimizer, device)

print(f'Loss: {avg_loss:.4f}')

writer.add_scalar('Loss/Train', avg_loss, epoch)

#### if avg_loss < best_loss:

#### best_loss = avg_loss

torch.save(model.state_dict(), config.MODELS_DIR / 'model.pt')

print('模型保存成功')

#### if __name__ == '__main__':

train()

#### 模型预测

# predict.py

import torch

import config

from tokenizer import JiebaTokenizer

from model import ReviewAnalyzeModel

def predict_batch(input_tensor, model):

#### """

对一个 batch 的输入进行预测。

:param input_tensor: 输入张量，形状 (batch_size, seq_len)。

:param model: 模型。

:return: 概率列表。

#### """

model.eval()

with torch.no_grad():

# 前向传播获取 logits

output = model(input_tensor)

# 使用 sigmoid 将 logits 转换为概率

probs = torch.sigmoid(output)

return probs.tolist()

def predict(user_input, model, tokenizer, device):

#### """

对单条用户输入进行预测。

:param user_input: 用户输入文本。

:param model: 模型。

:param tokenizer: 分词器。

:param device: 设备。

:return: 概率值。

#### """

# 编码并填充输入文本

input_ids = tokenizer.encode(user_input, config.SEQ_LEN)

# 转换为张量并移动到设备

input_tensor = torch.tensor([input_ids], dtype=torch.long).to(device)

# 获取预测概率

probs = predict_batch(input_tensor, model)

prob = probs[0]

#### return prob

def run_predict():

#### """

启动预测交互程序。

#### """

device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

# 加载 tokenizer

tokenizer = JiebaTokenizer.from_vocab(config.PROCESSED_DATA_DIR / 'vocab.txt')

# 创建并加载模型

model = ReviewAnalyzeModel(

vocab_size=tokenizer.vocab_size,

padding_idx=tokenizer.pad_token_index

).to(device)

model.load_state_dict(torch.load(config.MODELS_DIR / 'model.pt'))

print('请输入要预测的评论：（输入 q 或 quit 退出）')

#### while True:

user_input = input('> ')

if user_input in ['q', 'quit']:

print('退出程序')

#### break

#### if not user_input:

print('输入为空，请重新输入')

#### continue

# 预测结果

prob = predict(user_input, model, tokenizer, device)

if prob > 0.5:

print(f'正面评价（置信度：{prob:.2f}）')

else:

print(f'负面评价（置信度：{1 - prob:.2f}）')

#### if __name__ == '__main__':

run_predict()

#### 模型评估

# evaluate.py

import torch

from tokenizer import JiebaTokenizer

import config

from model import ReviewAnalyzeModel

from dataset import get_dataloader

from predict import predict_batch

def evaluate(model, dataloader, device):

#### """

模型评估。

:param model: 模型。

:param dataloader: 数据加载器。

:param device: 设备。

:return: 准确率。

#### """

#### total_count = 0

#### correct_count = 0

model.eval()

for inputs, targets in dataloader:

# 数据转移到设备

inputs = inputs.to(device)

targets = targets.tolist()

# 获取预测概率

probs = predict_batch(inputs, model)

# 统计准确率

for prob, target in zip(probs, targets):

pred_label = 1 if prob > 0.5 else 0

#### if pred_label == target:

#### correct_count += 1

#### total_count += 1

return correct_count / total_count

def run_evaluate():

#### """

运行评估流程。

#### """

device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

tokenizer = JiebaTokenizer.from_vocab(config.PROCESSED_DATA_DIR / 'vocab.txt')

model = ReviewAnalyzeModel(

vocab_size=tokenizer.vocab_size,

padding_idx=tokenizer.pad_token_index

).to(device)

model.load_state_dict(torch.load(config.MODELS_DIR / 'model.pt'))

dataloader = get_dataloader(train=False)

acc = evaluate(model, dataloader, device)

print("========== 评估结果 ==========")

print(f"准确率：{acc:.4f}")

print("=============================")

#### if __name__ == '__main__':

run_evaluate()

#### 配置文件

# config.py

# 项目根目录

from pathlib import Path

# 项目根目录

ROOT_DIR = Path(__file__).parent.parent

# 数据路径

RAW_DATA_DIR = ROOT_DIR / 'data' / 'raw'

PROCESSED_DATA_DIR = ROOT_DIR / 'data' / 'processed'

# 模型与日志路径

MODELS_DIR = ROOT_DIR / 'models'

#### LOG_DIR = ROOT_DIR / 'logs'

# 训练参数

#### SEQ_LEN = 128 # 输入序列长度

#### BATCH_SIZE = 64 # 批大小

#### EMBEDDING_DIM = 64 # 嵌入层维度

HIDDEN_DIM = 128 # LSTM 隐藏层维度

#### LEARNING_RATE = 1e-3 # 学习率

#### EPOCHS = 30 # 总训练轮数

### 存在问题

### 概述

尽管循环神经网络（RNN）在处理序列数据方面具有天然优势，但它在实际应用中面临一个非常严重的问题：长期依赖建模困难。这指的是：在训练过程中，当输入序列很长时，模型难以有效学习早期输入对最终输出的影响。

### 问题分析

上述问题的根本原因在于训练过程中存在的梯度消失或梯度爆炸问题。

在训练RNN时，采用的是时间反向传播（Backpropagation Through Time, BPTT）方法，在反向传播过程中，梯度需要在每个时间步上不断链式传递，下图为RNN在训练过程中的计算图：

高清大图：

根据上述计算图，可以得出

其中每一项表示每条路径对贡献。

展开早期时间步的某一条路径（例如）可以得到

展开其中一环（为简单起见，按照标量推导）

现有，令

#### 则有

可得，

所以，早期路径的展开可以写为：

可以看到上述公式中有很多次的连乘，其中的范围是(0,1]，如下图所示

所以若也小于1，那么经过的多次连乘，早期路径（例如）的值就会指数级衰减，并迅速接近于0，这个现象称为梯度消失。

由于早期时间步的梯度值几乎为0，所以总梯度几乎只会受到最近时间步的输入影响，换句话说，在权重参数更新（）时，早期输入的信息几乎不会对的更新产生贡献。

这就导致模型只能学到短期依赖，而无法学到长期依赖。

另外，若大于1（大到大于1），那么经过的多次连乘，早期路径（例如）的值就会指数级增长，这个现象称为梯度爆炸，梯度爆炸又会使得参数更新极不稳定。

这两个问题是制约RNN 学习长期依赖的主要瓶颈。

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
