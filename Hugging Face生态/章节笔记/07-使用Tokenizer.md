# 使用Tokenizer

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 概述

前文提到过，Transformers库中的Tokenizer包括如下功能：

#### 子词切分

#### 编码映射

#### 添加特殊Toke

#### 截断与补齐

#### 生成辅助输入

下面逐一进行演示：

### 常用API

### 分词（tokenize）

from transformers import AutoTokenizer

# 加载分词器和模型

tokenizer = AutoTokenizer.from_pretrained("./pretrained/bert-base-chinese")

tokens = tokenizer.tokenize("我爱自然语言处理")

print(tokens)

#### 输出内容如下

['我', '爱', '自', '然', '语', '言', '处', '理']

### token转ID（convert_tokens_to_ids）

from transformers import AutoTokenizer

# 加载分词器和模型

tokenizer = AutoTokenizer.from_pretrained("./pretrained/bert-base-chinese")

tokens = tokenizer.tokenize("我爱自然语言处理")

ids = tokenizer.convert_tokens_to_ids(tokens)

print(ids)

#### 输出内容如下

[2769, 4263, 5632, 4197, 6427, 6241, 1905, 4415]

### ID转token（convert_ids_to_tokens）

from transformers import AutoTokenizer

# 加载分词器和模型

tokenizer = AutoTokenizer.from_pretrained("./pretrained/bert-base-chinese")

ids = [2769, 4263, 5632, 4197, 6427, 6241, 1905, 4415]

tokens = tokenizer.convert_ids_to_tokens(ids)

print(tokens)

#### 输出内容如下

['我', '爱', '自', '然', '语', '言', '处', '理']

### 编码（encode）

编码是将 tokenize + convert_tokens_to_ids 合并后的结果，通常还会自动添加特殊符号（如 [CLS] 和 [SEP]），除此之外，还支持padding、truncate等功能。

from transformers import AutoTokenizer

# 加载分词器和模型

tokenizer = AutoTokenizer.from_pretrained("./pretrained/bert-base-chinese")

ids = tokenizer.encode("我爱自然语言处理")

print(ids)

#### 输出内容如下

[101, 2769, 4263, 5632, 4197, 6427, 6241, 1905, 4415, 102]

注：可通过add_special_tokens=False参数禁止添加特殊符号

### 解码（decode）

解码会将一个 token ID 序列还原为对应的原始文本（或接近的文本）。

from transformers import AutoTokenizer

# 加载分词器和模型

tokenizer = AutoTokenizer.from_pretrained("./pretrained/bert-base-chinese")

ids = [101, 2769, 4263, 5632, 4197, 6427, 6241, 1905, 4415, 102]

string = tokenizer.decode(ids)

print(string)

输出内容如下：

[CLS] 我 爱 自 然 语 言 处 理 [SEP]

注：可通过skip_special_tokens=True参数跳过特殊符号

### tokenizer() 方法（即 __call__）

这是最推荐的接口，用于直接构造模型所需的输入，其基本用法如下

from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("./pretrained/bert-base-chinese")

#### text = "我爱自然语言处理"

# 编码文本为模型输入格式

inputs = tokenizer(text)

print(inputs)

输出内容如下：

{ 'input_ids': [101, 2769, 4263, 5632, 4197, 6427, 6241, 1905, 4415, 102], 'token_type_ids': [0, 0, 0, 0, 0, 0, 0, 0, 0, 0], 'attention_mask': [1, 1, 1, 1, 1, 1, 1, 1, 1, 1]}

除去text，tokenizer还提供了多个重要参数：

inputs = tokenizer(

text,

padding=True,

truncation=True,

max_length=128,

#### return_tensors="pt"

)

各参数含义如下请参考官方文档。

此外，tokenizer()方法还支持直接对多个文本组成的列表进行批量处理，非常适合用于模型训练或推理。

from transformers import AutoTokenizer

# 加载分词器和模型

tokenizer = AutoTokenizer.from_pretrained("./pretrained/bert-base-chinese")

texts = ["我爱自然语言处理", "我爱人工智能", "我们一起学习"]

inputs = tokenizer(

texts,

padding="max_length", # 自动补齐

truncation=True, # 自动截断

max_length=10, # 统一最大长度

return_tensors="pt" # 返回 PyTorch 张量格式

)

print(inputs)

输出内容是一个包含三个字段的字典，每个字段是形状为 (batch_size, seq_len) 的张量：

{

'input_ids': tensor([[ 101, 2769, 4263, 5632, 4197, 6427, 6241, 1905, 4415, 102],

[ 101, 2769, 4263, 782, 2339, 3255, 5543, 102, 0, 0],

[ 101, 2769, 812, 671, 6629, 2110, 739, 102, 0, 0]]),

'token_type_ids': tensor([[0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

[0, 0, 0, 0, 0, 0, 0, 0, 0, 0],

[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]),

'attention_mask': tensor([[1, 1, 1, 1, 1, 1, 1, 1, 1, 1],

[1, 1, 1, 1, 1, 1, 1, 1, 0, 0],

[1, 1, 1, 1, 1, 1, 1, 1, 0, 0]])

}

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
