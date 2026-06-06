# 集合Set

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

集合是无序的，且不包含重复元素。

集合使用 {} 定义，数据之间使用 , 分隔，也可以使用set()定义。

集合没有索引，所以不能通过切片方式访问集合元素。

集合中元素可以是不同的类型。

集合可以进行数学上的集合操作，如并集、交集和差集。

集合适用于需要快速成员检查、消除重复项和集合运算的场景。

### 创建集合

可以通过{}或set()创建集合，但创建空集合需要使用set()而非{}，因为{}会创建空字典。

set1 = {1, 2, 3}

set2 = set([1, 2, 3]) # 使用set()函数从列表创建集合

set3 = set()

print(set1, set2, set3)

也可以通过集合推导式创建集合。

set1 = {x for x in range(10) if x % 2 == 0}

print(set1) # {0, 2, 4, 6, 8}

### 向集合中添加元素

set1 = {1, 2, 3}

set1.add(4)

set1.add(5)

print(set1)

### 从集合中删除元素

set1 = {1, 2, 3}

set1.remove(2)

print(set1)

### 检查成员是否为集合中元素

set1 = {1, 2, 3, 4, 5}

print(2 in set1) # True

### 获取集合长度

set1 = {1, 2, 3, 4, 5}

print(len(set1)) # 5

### 求集合中元素的最大值、最小值、加和

set1 = {1, 2, 3, 4, 5}

print(max(set1)) # 5

print(min(set1)) # 1

print(sum(set1)) # 15

### 遍历集合

my_set = {1, 2, 3, 4, 5}

#### for item in my_set:

print(item)

### 常用函数

| 函数 | 说明 |
| --- | --- |
| set.add(x) | 添加元素 |
| set.update(x) | 添加元素，x可以为列表、元组、字符串、字典等可迭代对象 |
| set.union(x) | 添加元素后返回一个新的集合，x可以为列表、元组、字符串、字典等可迭代对象 |
| set.remove(x) | 从集合中移除x，x不存在则报错 |
| set.discard(x) | 从集合中移除x，x不存在也不报错 |
| set.pop() | 随机取出集合中的一个元素，如果集合为空则报错 |
| set.clear() | 清空集合 |
| set.difference(x1,...) | 求set1和x1的差集，返回一个新的集合 |
| set.difference_update(x1,...) | 求set1和x1的差集 |
| set.intersection(x1,...) | 求set1和x1的交集，返回一个新的集合 |
| set.intersection_update(x1,...) | 求set1和x1的交集 |
| set1 & set2 | 两集合求交集 |
| set1 \| set2 | 两集合求并集 |
| set1 - set2 | 两集合求差集 |
| set1.isdisjoint(set2) | 判断两集合是否没有交集 |
| set1.issubset(set2) | 判断set1是否为set2的子集 |
| set1.issuperset(set2) | 判断set2是否为set1的子集 |
| set1.symmetric_difference(set2) | 求两集合中不重复的元素，返回一个新的集合 |
| set1.symmetric_difference_update(set2) | 求两集合中不重复的元素 |
| set.copy() | 拷贝集合 |
| len(set) | 返回集合元素个数 |
| max(set) | 求集合中元素的最大值 |
| min(set) | 求集合中元素的最小值 |
| sum(set) | 求集合中元素的加和 |

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
