# numpy常用函数

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 基本函数

| 函数 | 说明 |
| --- | --- |
| np.abs() | 元素的绝对值，参数是 number 或 array |
| np.ceil() | 向上取整，参数是 number 或 array |
| np.floor() | 向下取整，参数是 number 或 array |
| np.rint() | 四舍五入，参数是 number 或 array<br>四舍六入：当需要舍入的数字小于 5 时，直接舍去；当需要舍入的数字大于 5 时，进位。<br>五成双：当需要舍入的数字恰好是 5 时，会看 5 前面的数字，如果是偶数则直接舍去 5，如果是奇数则进位。 |
| np.isnan() | 判断元素是否为NaN(Not a Number) ，参数是 number 或 array |
| np.multiply() | 元素相乘，参数是 number 或 array。如果第二个参数传递的是number，原数组中所有元素乘以这个数字，返回新的数组；如果第二个参数也是一个数组，是将两个数组中对应位置的元素相乘，返回一个新的数组，其形状与输入数组相同。 |
| np.divide() | 元素相除，参数是 number 或 array |
| np.where(condition, x, y) | 三元运算符，x if condition else y |

arr1 = np.random.randn(2, 3)

print(arr1)

print(np.abs(arr1))

print(np.ceil(arr1))

print(np.floor(arr1))

print(np.rint(arr1))

print(np.isnan(arr1))

print(np.multiply(arr1, 2))

print(np.divide(arr1, arr1))

print(np.where(arr1 > 0, 1, 0))

### 统计函数

| 函数 | 说明 |
| --- | --- |
| np.mean() | 所有元素的平均值 |
| np.sum() | 所有元素的和 |
| np.max() | 所有元素的最大值 |
| np.min() | 所有元素的最小值 |
| np.std() | 所有元素的标准差 |
| np.var() | 所有元素的方差 |
| np.argmax() | 最大值的下标索引值 |
| np.argmin() | 最小值的下标索引值 |
| np.cumsum() | 返回一个一维数组，每个元素都是之前所有元素的累加和 |
| np.cumprod() | 返回一个一维数组，每个元素都是之前所有元素的累乘积 |

多维数组在计算时默认计算全部维度，可以使用axis参数指定按某一维度为轴心统计，axis=0按列统计、axis=1按行统计。

arr1 = np.random.randint(1, 5, (2, 3))

print(arr1)

print(np.mean(arr1))

print(np.sum(arr1))

print(np.max(arr1))

print(np.min(arr1))

print(np.std(arr1))

print(np.var(arr1))

print(np.argmax(arr1))

print(np.argmin(arr1))

print(np.cumsum(arr1))

print(np.cumprod(arr1))

print(np.cumprod(arr1, axis=1))

### 比较函数

| 函数 | 说明 |
| --- | --- |
| np.any() | 至少有一个元素满足指定条件，就返回True |
| np.all() | 所有的元素都满足指定条件，才返回True |

arr1 = np.array([1, 2, 3, 4, 5])

print(np.any(arr1 > 3))

print(np.all(arr1 > 3))

### 排序函数

ndarray.sort()：就地排序（直接修改原数组）。

arr1 = np.random.randint(0, 10, (3, 3))

print(arr1)

arr1.sort()

print(arr1)

arr1.sort(axis=0)

print(arr1)

axis：指定排序的轴。默认值为 -1，表示沿着最后一个轴进行排序。在二维数组中，axis = 0 表示按列排序，axis = 1 表示按行排序。

在 NumPy 中，轴是对数组维度的一种抽象描述。对于多维数组，每个维度都对应一个轴，轴的编号从 0 开始。对于二维数组，它有两个轴：

轴 0：代表垂直方向，也就是行的方向。可以把二维数组想象成一个表格，轴 0 就像是表格中从上到下的行索引方向对列数据排序，所以axis=0表示按列排序。

轴 1：代表水平方向，也就是列的方向。就像是表格中从左到右的列索引方向对行数据进行排序，所以axis=1表示按行排序。

np.sort()：返回排序后的副本（创建新的数组）。

arr1 = np.random.randint(0, 10, (3, 3))

print(arr1)

print(np.sort(arr1))

### 去重函数

np.unique()：计算唯一值并返回有序结果。

arr1 = np.random.randint(0, 5, (3, 3))

print(arr1)

print(np.unique(arr1))

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
