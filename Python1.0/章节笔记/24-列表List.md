# 列表List

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

列表是一个可变的、有序的元素集合。

列表使用 [] 定义，数据之间使用 , 分隔。

列表中每个元素都有对应的位置值，称为索引或下标，索引从起始从0开始向后逐个递增，并且从末尾从-1开始逐个向前递减。

列表中元素可以是不同的类型。

### 创建列表

list1 = [100, 200, 300, 400, 500]

### 访问列表

### 通过索引获取列表中元素

list1 = [100, 200, 300, 400, 500]

print(list1[1]) # 200

print(list1[-2]) # 400

### 列表切片

list1 = [100, 200, 300, 400, 500]

print(list1) # 取全部元素

print(list1[:]) # 复制整个列表

print(list1[2:4]) # 取索引从2开始到4(不包含)的元素

print(list1[2:]) # 取索引从2开始到末尾的元素

print(list1[:2]) # 取索引从0开始到2(不包含)的元素

print(list1[2:-1]) # 取索引从2开始到-1(不包含)的元素

print(list1[::-1]) # 倒序取元素

### 向列表中添加元素

list1 = [100, 200, 300, 400, 500]

list1.append(600) # 在列表末尾追加元素

list1.insert(2,700) # 在列表指定的位置追加元素

print(list1)

### 列表相加

list1 = [100, 200, 300]

list2 = ["a", "b", "c"]

print(list1 + list2) # [100, 200, 300, 'a', 'b', 'c']

### 列表乘法

list1 = [100, 200, 300]

print(list1 * 2) # [100, 200, 300, 100, 200, 300]

### 修改列表中元素

### 通过下标修改。

list1 = [100, 200, 300, 400, 500]

list1[0] = -1

print(list1)

### 通过切片修改。

list1 = [100, 200, 300, 400, 500]

list1[2:4] = ["a", "b", "c"]

print(list1)

### 检查成员是否为列表中元素

list1 = [100, 200, 300]

print(100 in list1) # True

### 获取列表长度

list1 = [100, 200, 300]

print(len(list1)) # 3

### 求列表中元素的最大值、最小值、加和

list1 = [100, 200, 300, 400, 500]

print(max(list1)) # 500

print(min(list1)) # 100

print(sum(list1)) # 1500

### 遍历列表

### 直接遍历列表元素

list1 = [100, 200, 300, 400, 500]

#### for i in list1:

print(i)

### 通过下标遍历列表

list1 = [100, 200, 300, 400, 500]

for i in range(len(list1)):

print(i, list1[i])

### 使用enumerate()同时获取列表的下标和元素

list1 = [100, 200, 300, 400, 500]

for i, val in enumerate(list1):

print(i, val)

### 删除列表指定位置元素或者切片

list1 = [100, 200, 300, 400, 500]

del list1[2]

print(list1)

### 嵌套列表

列表中元素可以为列表。

list1 = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

#### for inner_list in list1:

print(inner_list)

### 列表推导式

列表推导式是 Python 中一种简洁创建列表的方式，它将一个可迭代对象（如列表、元组、集合、字符串等）的元素通过某种运算或条件筛选后生成一个新的列表。

#### 基础的列表推导式

squares = [x**2 for x in range(5)]

print(squares) # [0, 1, 4, 9, 16]

#### 带条件的列表推导式

squares = [x**2 for x in range(10) if x % 2 == 0]

print(squares) # [0, 4, 16, 36, 64]

#### 使用现有列表的列表推导式

list1 = [1, 2, 3, 4, 5]

squares = [x**2 for x in list1]

print(squares) # [1, 4, 9, 16, 25]

#### 包含多个循环的列表推导式

list1 = [1, 2, 3, 4, 5]

list2 = ["a", "b", "c", "d", "e"]

tuple_list = [(i, j) for i in list1 for j in list2]

print(tuple_list)

### zip()函数

zip() 函数可将多个可迭代对象中对应元素打包为一个个元组。

list1 = [1, 2, 3, 4, 5]

list2 = ["a", "b", "c", "d", "e"]

zipped = zip(list1, list2)

print(list(zipped))

### 常用函数

| 函数 | 说明 |
| --- | --- |
| list.insert(index,x) | 在指定位置插入x |
| list.append(x) | 在列表末尾追加x |
| list1.extend(list2) | 在列表1的末尾追加列表2的数据 |
| del list[index] | 删除指定位置的数据或切片 |
| list.remove(x) | 删除第一次出现的x |
| list.pop([index]) | 删除指定位置的数据，默认为末尾数据 |
| list.clear() | 清空列表中元素 |
| list[index] = x | 修改指定位置的数据 |
| list1[start:end] = list2 | 修改列表切片的数据 |
| sorted(list[,reverse=True]) | 返回排序后的新列表，可选降序 |
| list.sort([reverse=True]) | 对列表就地排序，可选降序 |
| list.reverse() | 反转列表中的元素 |
| list.index(x[,start,[,end]]) | 返回x在列表中首次出现的位置，可指定起始和结束范围 |
| list.count(x) | 返回x的数量 |
| len(list) | 返回列表元素个数 |
| max(list) | 返回列表中最大值 |
| min(list) | 返回列表中最小值 |
| sum(list) | 返回列表中所有元素和 |
| list.copy() | 拷贝列表 |
| list(x) | 将序列转换为列表 |

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
