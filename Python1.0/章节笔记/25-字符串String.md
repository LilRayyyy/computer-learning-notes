# 字符串String

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

字符串是不可变的、有序的。

字符串中元素不可修改。

字符串使用单引号、双引号或三重引号定义。

字符串中每个值都有对应的位置值，称为索引或下标，索引从起始从0开始向后逐个递增，并且从末尾从-1开始逐个向前递减。

### 创建字符串

#### str1 = "hello world"

### 访问字符串

#### str1 = "hello world"

print(str1[0])

print(str1[-1])

print(str1[4:-3])

### 字符串相加

#### str1 = "hello world"

#### str2 = "dlrow olleh"

print(str1 + str2) # hello worlddlrow olleh

### 字符串乘法

#### str1 = "hello world"

print(str1 * 2) # hello worldhello world

### 检查成员是否为字符串中元素

#### str1 = "hello world"

print("lo" in str1) # True

### 原始字符串

所有的字符串按照字面意思处理，没有转义字符。需在字符串前加上r / R。

print("hello\nworld")

print(r"hello\nworld")

### 常用函数

| 函数 | 说明 |
| --- | --- |
| str.replace(old,new[,max]) | 把将字符串中的old替换成new,如果指定max，则替换不超过max次 |
| str.split([x][,n]) | 按x分隔字符串，默认按任何空白字符串分隔并在结果中丢弃空字符串。可指定最大分隔次数 |
| str.rsplit([x][,n]) | 与split()类似，从右边开始分隔 |
| x.join(seq) | 以x作为分隔符，将序列中所有的字符串合并为一个新的字符串 |
| str.strip([x]) | 截掉字符串两边的空格或指定字符 |
| str.lstrip([x]) | 截掉字符串左边的空格或指定字符 |
| str.rstrip([x]) | 截掉字符串右边的空格或指定字符 |
| str.removeprefix() | 截掉字符串指定前缀 |
| str.removesuffix() | 截掉字符串指定后缀 |
| str.upper() | 将所有字符转为大写 |
| str.lower() | 将所有字符转为小写 |
| str.swapcase() | 反转字符串中字母大小写 |
| str.capitalize() | 将字符串第一个字母变为大写，其他字母变为小写 |
| str.title() | 将字符串每个单词首字母大写 |
| str.casefold() | 返回适合无大小写比较的字符串版本 |
| len(str) | 返回字符串长度 |
| max(str) | 返回字符串中最大值 |
| min(str) | 返回字符串中最小值 |
| str.find(x[,start][,end]) | 返回字符串中第一个x的索引值，不存在则返回-1，可指定字符串开始结束范围 |
| str.rfind(x[,start][,end]) | 与find()类似，从右边开始查找 |
| str.index(x[,start][,end]) | 返回字符串中第一个x的索引值，不存在则报错，可指定字符串开始结束范围 |
| str.rindex(x[,start][,end]) | 与index()类似，从右边开始查找 |
| str.count(x[,start][,end]) | 返回字符串中x的个数，可指定字符串开始结束范围 |
| str.startswith(x[,start][,end]) | 检查字符串是否以x开头，可指定字符串开始结束范围 |
| str.endswith(x[,start][,end]) | 检查字符串是否以x结尾，可指定字符串开始结束范围 |
| str.isspace() | 检查字符串是否非空且只包含空白 |

### 其他函数

| 函数 | 说明 |
| --- | --- |
| str.center(width[,x]) | 返回长度为width且居中的字符串，空白使用x填充，默认为空格 |
| str.ljust(width[,x]) | 返回长度为width且左对齐的字符串，空白使用x填充，默认为空格 |
| str.rjust(width[,x]) | 返回长度为width且右对齐的字符串，空白使用x填充，默认为空格 |
| str.zfill(width) | 返回长度为width且右对齐的字符串，空白使用0填充 |
| str.splitlines([keepends]) | 按行分隔字符串，返回每行字符串组成的列表，可选是否保留换行符 |
| str.partition(x) | 使用x将字符串分隔为3部分，如果分隔后不足3部分或字符串中没有x则以空白填充 |
| str.rpartition(x) | 与partition()类似，从右边开始分隔 |
| str.encode(encoding='UTF-8',errors='strict') | 对字符串使用指定格式编码，并指定错误处理方案 |
| str.expandtabs([tabsize]) | 将字符串中\t转化为空格，可指定每个\t空格数 |
| str.format_map(dict) | 使用字典等映射关系数据来格式化字符串 |
| str.isalnum() | 检查字符串是否非空且只包含字母(英文字母+汉字)和数字 |
| str.isalpha() | 检查字符串是否非空且只包含字母(英文字母+汉字) |
| str.isascii() | 检查字符串是否只包含ASCII字符，空字符串也是ASCII |
| str.isdecimal() | 检查字符串是否非空且只包含十进制字符 |
| str.isdigit() | 检查字符串是否非空且只包含数字 |
| str.isidentifier() | 检查字符串是否是有效的标识符 |
| str.isupper() | 检查字符串中是否包含至少一个区分大小写的字符，且所有这些(区分大小写的)字符都是大写 |
| str.islower() | 检查字符串中是否包含至少一个区分大小写的字符，且所有这些(区分大小写的)字符都是小写 |
| str.isnumeric() | 检查字符串是否非空且只包含数值字符 |
| str.isprintable() | 检查字符串是否可打印 |
| str.istitle() | 检查字符串是否非空且符合title格式 |
| str.maketrans(str1,str2[,str3]) | 生成翻译表供translate()使用。如果只传一个参数，它必须是将Unicode序号（整数）或字符映射到Unicode序号、字符串或None的字典。然后，字符键将转换为序数。如果传两个参数，需要str1和str2为等长的字符串，并且在生成的字典中，str1中的每个字符都将映射到str2中相同位置的字符。如果有第三个参数，它必须是一个字符串，其字符将在结果中映射到None |
| str.translate() | 使用给定的翻译表替换字符串中的每个字符 |

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
