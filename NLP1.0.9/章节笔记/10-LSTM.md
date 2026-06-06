# LSTM

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 概述

为了缓解RNN梯度消失或者梯度爆炸的问题，Hochreiter 和 Schmidhuber 于 1997 年提出了长短期记忆网络（Long Short-Term Memory, LSTM）。

### 基础结构

LSTM 通过引入特殊的记忆单元（Memory Cell，图中的），有效提升了模型对长序列依赖关系的建模能力。其沿时间步展开后的结构如下图所示：

其内部结构如下图所示，核心结构是三个“门”，分别是遗忘门、输入门和输出门。

各部分具体说明如下：

记忆单元（Memory Cell）

记忆单元负责在序列中长期保存关键信息。它相当于一条“信息通道”，在多个时间步之间直接传递信息（记忆单元是缓解梯度消失和梯度爆炸问题的核心），如下图中的。

遗忘门（Forget Gate）

遗忘门决定当前时间步要忘记多少过去的记忆。

例如在上一节的输入法智能提示案例中，假如历史输入为：“小帅是一名程序员，他每天都加班；”，然后当前时间步的输入为“小美”，意味着当前的主语变为了“小美”，后续应该生成和“小美”相关的内容，所以此时记忆单元就应该忘记之前的主语信息“小帅”。

遗忘门会根据上一个时间步的隐藏状态和当前时间步的输入，生成一个0到1之间的控制系数，然后与上一个时间步的记忆单元状态相乘，从而动态调整哪些信息应该被遗忘。

遗忘门的计算公式为：

输入门（Input Gate）

输入门控制要从当前时间步的输入向记忆单元存入多少新的信息。例如上述案例中，当前时间步的输入为“小美”，所以此时记忆单元就应该存入新的主语信息“小美”。

当前时间步的信息由当前输入和上一个隐藏状态计算而成，同时输入门也由当前输入和上一个隐藏状态计算而成，然后新的信息和输入门相乘得到需要存入记忆单元的信息，如下图所示

当前时间步的信息计算公式为：

输入门的计算公式为：

综上所述可以得到记忆单元更新的完整公式为：

图中的⊙符号为阿达玛乘积（Hadamard product），表示逐元素相乘。

输出门（Output Gate）

输出门控制从记忆单元中读取多少信息作为当前时间步的隐藏状态进行输出。例如上述输入法智能提示案例中，记忆单元中存入新主语信息“小美”之后，当前时间步就应该从记忆单元中提取该主语信息，生成与“小美”相关的内容。

输出门同样由当前时间步的输入和上一个时间步的隐藏状态计算而成，如下图所示。

输出门的计算公式为：

当前时间步输出的隐藏状态计算公式为：

LSTM的完整结构如下图所示：

思考题：LSTM为何能缓解梯度消失和梯度爆炸？

LSTM的计算图如下：

高清大图：

LSTM通过引入记忆单元（Memory Cell），在时间步之间提供了一条稳定的梯度传播路径。

记忆单元的更新公式为：

所以（简单起见，按照标量推导）。

在反向传播时，沿记忆单元路径，梯度传播实际上是多个连乘的结果。虽然每个的取值小于1，但通常较接近于1。这是因为由遗忘门生成，在一般任务中，遗忘门倾向于“记得多、忘得少”，因此 的值通常较大。

由于乘积中的每一项 较接近1，整体衰减速度远小于传统RNN中隐藏状态链式传播时的指数衰减。这使得早期时间步的输入，能够通过记忆单元路径稳定地影响到最终的总梯度，从而有效参与参数的更新，保证了模型对长序列依赖的学习能力。

### 多层结构

与RNN类似，LSTM 也可以通过堆叠多个层来构建更深的网络，以增强模型对序列特征的建模能力。

在多层 LSTM 中，每一层 LSTM 的输出隐藏状态，会作为下一层 LSTM 的输入，同时每一层都维护独立的记忆单元。通过层层传递和提取信息，多层结构能够捕捉更复杂、更抽象的时序特征。

具体结构如下图所示：

### 双向结构

对于 LSTM，同样可以通过双向机制，利用序列中的过去信息和未来信息，进一步提升模型的建模能力。

在双向 LSTM 中，使用两套独立的 LSTM 网络：

正向 LSTM 按时间顺序处理输入序列；

反向 LSTM 按逆时间顺序处理输入序列。

每个时间步同时得到两个隐藏状态，通常将它们进行拼接，形成最终的输出，具体结构如下图所示：

### 多层+双向结构

对于LSTM而言，多层结构和双向结构也可组合使用，每层都是一个双向LSTM，如下图所示：

### API使用

torch.nn.LSTM是 PyTorch 中实现长短期记忆网络（Long Short-Term Memory, LSTM）的模块。它用于对序列数据建模，在自然语言处理（NLP）、时间序列预测等任务中广泛使用。该模块支持单层或多层 LSTM，可选择是否使用双向结构（bidirectional）。

torch.nn.LSTM与torch.nn.RNN的API十分相似，主要区别在于相较于RNN，多了一个记忆单元需要处理。

### 参数说明

构造LSTM所需的参数如下：

torch.nn.LSTM(input_size, hidden_size, num_layers=1, bias=True, batch_first=False, dropout=0.0, bidirectional=False, proj_size=0, device=None, dtype=None)

各参数含义如下：

| 参数名 | 类型 | 说明 |
| --- | --- | --- |
| input_size | int | 每个时间步输入特征的维度（词向量维度） |
| hidden_size | int | 隐藏状态的维度 |
| num_layers | int | LSTM 层数，默认为 1 |
| nonlinearity | str | 激活函数，'tanh'（默认）或 'relu' |
| bias | bool | 是否使用偏置项，默认 True |
| batch_first | bool | 输入张量是否是 (batch, seq, feature)，默认 False 表示 (seq, batch, feature) |
| dropout | float | 除最后一层外，其余层之间的 dropout 概率 |
| bidirectional | bool | 是否为双向 LSTM，默认 False |
| proj_size | int | 隐藏状态的投影输出维度；若为 0，则不使用 projection。（详见官方文档） |
| device | torch.device or str | 模块的初始化设备，如 'cuda', 'cpu' |
| dtype | torch.dtype | 模块初始化时的默认数据类型，如 torch.float32, torch.float64 |

### 输入输出

示例代码如下：

lstm = torch.nn.LSTM()

output, (h_n, c_n) = lstm(input, (h_0, c_0))

输入输出内容如下：

| 输入 | input | 输入序列，形状为(seq_len, batch_size, input_size)，如果 batch_first=True，则为 (batch_size, seq_len, input_size) |
| --- | --- | --- |
|  | h_0 | 可选，初始隐藏状态，形状为 (num_layers × num_directions, batch_size, hidden_size) |
|  | c_0 | 可选，初始细胞状态，形状为 (num_layers × num_directions, batch_size, hidden_size) |
| 输出 | output | LSTM层的输出，包含最后一层每个时间步的隐藏状态，形状为 (seq_len, batch_size, num_directions × hidden_size )，如果如果 batch_first=True，则为(batch_size, seq_len, num_directions × hidden_size ) |
|  | h_n | 最后一个时间步的隐藏状态，包含每一层的每个方向，形状为 (num_layers × num_directions, batch_size, hidden_size) |
|  | c_n | 最后一个时间步的细胞状态，包含每一层的每个方向，形状为 (num_layers × num_directions, batch_size, hidden_size) |

输入输出形状如下：

#### 单层单向

#### 多层单向

#### 单层双向

#### 多层双向

### 案例实操（AI智评V2.0）

将上一节使用RNN实现的评论情感分析模型改为使用LSTM，并对比两者的效果。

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

# LSTM 层：提取序列特征

self.lstm = nn.LSTM(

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

# LSTM 处理序列

output, _ = self.lstm(embed) # (batch_size, seq_len, hidden_dim)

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

尽管 LSTM 相较传统 RNN 解决了长期依赖问题，性能大幅提升，但在实际应用中，仍存在一些明显的局限性和问题，主要包括：

#### 难以并行计算

LSTM 的时间步之间具有强依赖性（后一个时间步的输入依赖前一个时间步的输出），导致无法进行大规模并行加速，训练和推理速度受限。

参数量大，计算开销高

每个 LSTM 单元内部包含多个门控机制（输入门、遗忘门、输出门），每个门都需要独立计算，导致参数数量和计算量远大于普通 RNN。

在资源受限的场景下（如移动端、嵌入式设备），部署 LSTM 会面临挑战。

#### 长期依赖建模仍然有限

虽然 LSTM 延缓了梯度消失问题，但并不能完全消除。当序列极长时，模型依然难以有效捕捉非常远距离的依赖关系。

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
