# 字典Dictionary

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

一个无序的键值对集合，键是唯一的，而值可以重复。

字典使用 {} 定义，键（key）和值（value）使用 : 连接，每个键值对之间使用 , 分隔。如{key1 : value1, key2 : value2}

字典没有索引。

字典可以通过键来获取对应的值。

值可以取任何数据类型，但键必须是不可变的，如字符串、数字、元组。

### 创建字典

可以通过{}或dict()创建字典。

dict1 = {}

dict2 = dict()

dict3 = {"name": "Alice", "age": 18, "gender": "male"}

dict4 = dict(name="Bob", age=20, gender="female")

dict5 = dict([("name", "Tom"), ("age", 22), ("gender", "male")])

print(dict1)

print(dict2)

print(dict3)

print(dict4)

print(dict5)

也可以通过字典推导式创建字典。

squares = {x: x**2 for x in range(4)}

print(squares) # {0: 0, 1: 1, 2: 4, 3: 9}

### 访问字典

可通过 [] 访问字典中的元素。key不存在时会报错。

dict1 = {"name": "Alice", "age": 18, "gender": "male"}

print(dict1["name"]) # Alice

print(dict1["age"]) # 18

print(dict1["gender"]) # male

print(dict1["address"]) # 报错

也可以通过get()获取字典中的元素。key不存在时会返回None，也可以指定默认值。

dict1 = {"name": "Alice", "age": 18, "gender": "male"}

print(dict1.get("name")) # Alice

print(dict1.get("age")) # 18

print(dict1.get("gender")) # male

print(dict1.get("address")) # None

print(dict1.get("address", "earth")) # earth

### 向字典中添加元素

为字典指定的key赋值value，若key原本不存在则会被添加。

dict1 = {"name": "Alice", "age": 18, "gender": "male"}

dict1["address"] = "earth"

print(dict1)

### 修改字典中元素

通过key修改对应的value。

dict1 = {"name": "Alice", "age": 18, "gender": "male"}

dict1["name"] = "Bob"

print(dict1)

### 检查成员是否为字典中的key

dict1 = {"name": "Alice", "age": 81, "gender": "male"}

print("name" in dict1) # 检查key是否存在

print("Alice" in dict1) # 无法直接检查value是否存在

### 获取字典长度

dict1 = {"name": "Alice", "age": 81, "gender": "male"}

print(len(dict1)) # 3

### 遍历字典

my_dict = {'Name': 'Tom', 'Age': 17}

# 遍历出所有k

keys = my_dict.keys()

#### for k in keys:

print (k)

print("-" *20)

# 遍历出所有v

vals = my_dict.values()

print(vals)

#### for v in vals:

print (v)

print("-" *20)

# k-v遍历

keys = my_dict.keys()

#### for k in keys:

print (k + "---" + str(my_dict[k]))

print("-" *20)

kv = my_dict.items()

#### for i in kv:

print(i)

### 删除字典元素

my_dict = {'Name': 'Tom', 'Age': 17}

del my_dict['Name'] # 删除键 'Name'

# my_dict.clear() # 清空字典

# del my_dict # 删除字典

print (my_dict)

### 常用函数

| 函数 | 说明 |
| --- | --- |
| del dict[key] | 根据key删除键值对 |
| dict.pop(key[,default]) | 获取key所对应的value，同时删除该键值对，可设置默认值 |
| dict.popitem() | 取出字典中的最后插入的键值对，字典为空则报错 |
| dict.clear() | 清空字典 |
| dict1.update(dict2) | 将dict2中的键值对更新到dict1中 |
| dict.get(key[,default]) | 获取字典中key对应value，可设置默认值 |
| dict.setdefault(key[,default]) | 获取字典中key对应value，可设置默认值。若key不存在于字典中，将会添加key并将value设为默认值 |
| dict.keys() | 获取字典所有的key，返回一个视图对象。字典改变，视图也会跟着变化 |
| dict.values() | 获取字典所有的value，返回一个视图对象 |
| dict.items() | 获取字典所有的(key,value)，返回一个视图对象 |
| dict.copy() | 拷贝字典 |
| dict.fromkeys(seq[,default]) | 以序列seq中元素做字典的key创建一个新字典，可设置value的默认值 |

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
