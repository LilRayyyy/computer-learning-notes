# 元组Tuple

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

元组是一个不可变的、有序的元素集合。

不能对元组中的元素进行修改操作。

元组使用 () 定义，数据之间使用,分隔。

元组中每个元素都有对应的位置值，称为索引或下标，索引从起始从0开始向后逐个递增，并且从末尾从-1开始逐个向前递减。

元组中元素可以是不同的类型。

元组的使用方式与列表类似。

### 创建元组

tuple1 = (100, 200, 300, 400, 500)

元组中只包含一个元素时，需要在元素后面添加逗号，否则括号会被当作运算符使用。

tuple1 = (100,)

也可以通过元组推导式创建元组。

tuple_generator = (x for x in range(10)) # 获取生成器对象

print(tuple_generator)

tuple1 = tuple(tuple_generator) # 转换为元组

print(tuple1)

### 访问元组

tuple1 = (100, 200, 300, 400, 500)

print(tuple1[2])

print(tuple1[-1])

print(tuple1[2:4])

### 元组相加

tuple1 = (100, 200, 300)

tuple2 = ("a", "b", "c")

print(tuple1 + tuple2) # (100, 200, 300, 'a', 'b', 'c')

### 元组乘法

tuple1 = (100, 200, 300)

print(tuple1 * 2) # (100, 200, 300, 100, 200, 300)

### 检查成员是否为元组中元素

tuple1 = (100, 200, 300, 400, 500)

print(300 in tuple1) # True

### 获取元组长度

tuple1 = (100, 200, 300, 400, 500)

print(len(tuple1)) # 5

### 求元组中元素的最大值、最小值、加和

tuple1 = (100, 200, 300, 400, 500)

print(max(tuple1)) # 500

print(min(tuple1)) # 100

print(sum(tuple1)) # 1500

### 遍历元组

tuple1 = (100, 200, 300, 400, 500)

#### for i in tuple1:

print(i)

for i in range(len(tuple1)):

print(i, tuple1[i])

for i, val in enumerate(tuple1):

print(i, val)

### 元组的不可变

元组的不可变指的是元组所指向的内存中的内容不可变，但可以重新赋值。

tuple1 = (100, 200, 300)

print(id(tuple1), tuple1)

tuple1 = tuple1 + (1, 2, 3)

print(id(tuple1), tuple1)

如果元组中元素是可变数据类型，其嵌套项可以被修改。

tuple1 = (100, 200, 300, [1, 2, 3])

tuple1[3].append(4)

print(tuple1) # (100, 200, 300, [1, 2, 3, 4])

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
