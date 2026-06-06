# Pandas数据结构-Series

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

Series 是 Pandas 中的一个核心数据结构，类似于一个一维的数组，具有数据和索引。

Series 可以存储任何数据类型（整数、浮点数、字符串等），并通过标签（索引）来访问元素。Series 的数据结构是非常有用的，因为它可以处理各种数据类型，同时保持了高效的数据操作能力，比如可以通过标签来快速访问和操作数据。

### Series 特点：

一维数组：Series 中的每个元素都有一个对应的索引值。

索引： 每个数据元素都可以通过标签（索引）来访问，默认情况下索引是从 0 开始的整数，但你也可以自定义索引。

数据类型： Series 可以容纳不同数据类型的元素，包括整数、浮点数、字符串、Python 对象等。

大小不变性：Series 的大小在创建后是不变的，但可以通过某些操作（如 append 或 delete）来改变。

操作：Series 支持各种操作，如数学运算、统计分析、字符串处理等。

缺失数据：Series 可以包含缺失数据，Pandas 使用NaN（Not a Number）来表示缺失或无值。

自动对齐：当对多个 Series 进行运算时，Pandas 会自动根据索引对齐数据，这使得数据处理更加高效。

我们可以使用 Pandas 库来创建一个 Series 对象，并且可以为其指定索引（Index）、名称（Name）以及值（Values）：

### Series的创建

### 先安装pandas包，如果在Pycharm中加载不出来，可以通过如下命令安装

C:\Users\fuxiaofeng>conda activate python-2025-conda

(python-2025-conda) C:\Users\fuxiaofeng>conda install pandas

### 直接通过列表创建Series

import pandas as pd

s = pd.Series([4, 7, -5, 3])

print(s)

# 0 4

# 1 7

# 2 -5

# 3 3

# dtype: int64

Series的字符串表现形式为：索引在左边，值在右边。由于我们没有为数据指定索引，于是会自动创建一个0到N-1（N为数据的长度）的整数型索引。

### 通过列表创建Series时指定索引

s = pd.Series([4, 7, -5, 3], index=["a", "b", "c", "d"])

print(s)

# a 4

# b 7

# c -5

# d 3

# dtype: int64

### 通过列表创建Series时指定索引和名称

s = pd.Series([4, 7, -5, 3], index=["a", "b", "c", "d"],name="hello_python")

print(s)

# a 4

# b 7

# c -5

# d 3

# Name: hello_python, dtype: int6

### 直接通过字典创建Series

dic = {"a": 4, "b": 7, "c": -5, "d": 3}

s = pd.Series(dic)

print(s)

# a 4

# b 7

# c -5

# d 3

# dtype: int64

s1 = pd.Series(dic,index=["a","c"],name="aacc")

print(s1)

# a 4

# c -5

# Name: aacc, dtype: int64

### Series的常用属性

| 属性 | 说明 |
| --- | --- |
| index | Series的索引对象 |
| values | Series的值 |
| ndim | Series的维度 |
| shape | Series的形状 |
| size | Series的元素个数 |
| dtype或dtypes | Series的元素类型 |
| name | Series的名称 |
| loc[] | 显式索引，按标签索引或切片 |
| iloc[] | 隐式索引，按位置索引或切片 |
| at[] | 使用标签访问单个元素 |
| iat[] | 使用位置访问单个元素 |

import pandas as pd

arrs = pd.Series([11,22,33,44,55],name="demo",index=["a","b","c","d","e"])

# print(arrs)

# index Series的索引对象

print(arrs.index)

for i in arrs.index:

print(i)

# values Series的值

print(arrs.values)

# ndim Series的维度

print(arrs.ndim)

# shape Series的形状

print(arrs.shape)

# size Series的元素个数

print(arrs.size)

# dtype或dtypes Series的元素类型

print(arrs.dtype)

print(arrs.dtypes)

# name Series的名称

print(arrs.name)

# loc[] 显式索引，按标签索引或切片

print(arrs.loc["c"])

print(arrs.loc["c":"d"])

# iloc[] 隐式索引，按位置索引或切片

print(arrs.iloc[0])

print(arrs.iloc[0:3])

# at[] 使用标签访问单个元素

print(arrs.at["a"])

# iat[] 使用位置访问单个元素

print(arrs.iat[3])

### Series的常用方法

| 方法 | 说明 |
| --- | --- |
| head() | 查看前n行数据，默认5行 |
| tail() | 查看后n行数据，默认5行 |
| isin() | 元素是否包含在参数集合中 |
| isna() | 元素是否为缺失值（通常为 NaN 或 None） |
| sum() | 求和，会忽略 Series 中的缺失值 |
| mean() | 平均值 |
| min() | 最小值 |
| max() | 最大值 |
| var() | 方差 |
| std() | 标准差 |
| median() | 中位数 |
| mode() | 众数（出现频率最高的值），如果有多个值出现的频率相同且都是最高频率，这些值都会被包含在返回的 Series 中 |
| quantile(q,interpolation) | 指定位置的分位数<br>q的取值范围是 0 到 1 之间的浮点数或浮点数列表，如quantile(0.5)表示计算中位数（即第 50 百分位数）;<br>interpolation：指定在计算分位数时，如果分位数位置不在数据点上，采用的插值方法。默认值是线性插值 'linear'，还有其他可选值如 'lower'、'higher'、'midpoint'、'nearest' 等 |
| describe() | 常见统计信息 |
| value_count() | 每个元素的个数 |
| count() | 非缺失值元素的个数，如果要包含缺失值，用len() |
| drop_duplicates() | 去重 |
| unique() | 去重后的数组 |
| nunique() | 去重后元素个数 |
| sample() | 随机采样 |
| sort_index() | 按索引排序 |
| sort_values() | 按值排序 |
| replace() | 用指定值代替原有值 |
| to_frame() | 将Series转换为DataFrame |
| equals() | 判断两个Series是否相同 |
| keys() | 返回Series的索引对象 |
| corr() | 计算与另一个Series的相关系数<br>默认使用皮尔逊相关系数（Pearson correlation coefficient）来计算相关性。要求参与比较的数组元素类型都是数值型。<br>当相关系数为 1 时，表示两个变量完全正相关，即一个变量增加，另一个变量也随之增加。<br>当相关系数为 -1 时，表示两个变量完全负相关，即一个变量增加，另一个变量随之减少。<br>当相关系数为 0 时，表示两个变量之间不存在线性相关性。<br>例如，分析某地区的气温和冰淇淋销量之间的关系 |
| cov() | 计算与另一个Series的协方差 |
| hist() | 绘制直方图，用于展示数据的分布情况。它将数据划分为若干个区间（也称为 “bins”），并统计每个区间内数据的频数。<br>需要安装matplotlib包 |
| items() | 获取索引名以及值 |

import pandas as pd

import numpy as np

arrs = pd.Series([11,22,np.nan,None,44,22],index=['a','b','c','d','e','f'])

# head() 查看前n行数据，默认5行

print(arrs.head())

# tail() 查看后n行数据，默认5行

print(arrs.tail(3))

# isin() 判断数组中的每一个元素是否包含在参数集合中

print(arrs.isin([11]))

# isna() 元素是否为缺失值

print(arrs.isna())

# sum() 求和，会忽略 Series 中的缺失值

print(arrs.sum())

# mean() 平均值

print(arrs.mean())

# min() 最小值

print(arrs.min())

# max() 最大值

print(arrs.max())

# var() 方差

print(arrs.var())

# std() 标准差

print(arrs.std())

# print(arrs.var())

# median() 中位数

# 若数据集的元素个数为奇数，中位数就是排序后位于中间位置的数值。

# 若数据集的元素个数为偶数，中位数则是排序后中间两个数的平均值。

# 去除缺失值之后，arrs 就变成了 [11, 22, 44, 22]。

# 对 [11, 22, 44, 22] 进行排序，得到 [11, 22, 22, 44]

print(arrs.median())

# mode() 众数

print(arrs.mode())

# quantile() 指定位置的分位数，如quantile(0.5)

# 分位数：分位数是把一组数据按照从小到大的顺序排列后，分割成若干等份的数值点。

# 0.25 分位数就是将数据从小到大排序后，位于 25% 位置处的数值。

# 插值方法：当计算分位数时，若位置不是整数，就需要借助插值方法来确定分位数值。# "midpoint" 插值方法是指当分位数位置处于两个数据点之间时，取这两个数据点的

# 平均值作为分位数值。

# 对于有 n个数据点的有序数据集，q分位数的位置 i可以通过公式 i=(n−1)q来计

# 算。这里 n=4，q=0.25，则 i=(4−1)×0.25=0.75。这意味着 0.25 分位数处于第一个# 数据点（值为 11）和第二个数据点（值为 22）之间。使用 "midpoint" 插值方法，

# 分位数值就是这两个数据点的平均值，即 (11+22)÷2=16.5

print(arrs.quantile(0.25, interpolation="midpoint"))

# describe() 常见统计信息

print(arrs.describe())

# value_counts() 每个元素的个数

print(arrs.value_counts())

# count() 非缺失值元素的个数

print(arrs.count())

print(len(arrs))

# drop_duplicates() 去重 这里可以看出，底层None也作为NaN处理

print(arrs.drop_duplicates())

# unique() 去重后的数组

print(arrs.unique())

# nunique() 去重后非缺失值元素元素个数

print(arrs.nunique())

# sample() 随机采样

print(arrs.sample())

# sort_index() 按索引排序

print(arrs.sort_index())

# sort_values() 按值排序

print(arrs.sort_values())

# replace() 用指定值代替原有值

print(arrs.replace(22,"haha"))

# to_frame() 将Series转换为DataFrame

print(arrs.to_frame())

# equals() 判断两个Series是否相同

arr1 = pd.Series([1,2,3])

arr2 = pd.Series([1,2,3])

print(arr1.equals(arr2))

# keys() 返回Series的索引对象

print(arrs.index)

print(arrs.keys())

# corr() 计算与另一个Series的相关系数

# arr1.corr(arr2)：由于 arr1 和 arr2 的值完全相同，它们之间是完全正相关的，

#因此相关系数为 1。

# arr1.corr(arr3)：arr1 的值是递增的，而 arr3 的值是递减的，它们之间是完全

# 负相关的，所以相关系数为 -1。

# arr1.corr(arr4)：arr1 和 arr4 的值都是递增的，且变化趋势一致，它们之间是

# 完全正相关的，相关系数为 1。

# arr5.corr(arr6)：arr5 和 arr6 的值之间没有明显的线性关系，它们的相关系数

# 为 0。

arr3 = pd.Series([3,2,1])

arr4 = pd.Series([6,7,8])

arr5 = pd.Series([1, -1, 1, -1])

arr6 = pd.Series([1, 1, -1, -1])

print(arr1.corr(arr2))

print(arr1.corr(arr3))

print(arr1.corr(arr4))

print(arr5.corr(arr6))

# cov() 计算与另一个Series的协方差

# 协方差用于衡量两个变量的总体误差，其值的正负表示两个变量的变化方向关系：

# 正值表示同向变化，负值表示反向变化。

print(arr1.cov(arr3))

# hist() 绘制直方图

arr7 = pd.Series([3,2,1,1,1,2,2])

# 绘制直方图

# 直方图（Histogram）是一种用于展示数据分布的统计图表，它通过将数据划分为

# 若干个连续的区间（ bins ），统计每个区间内数据的频数或频率，并用矩形条的

# 高度表示该区间的数值分布情况

arr7.hist(bins=3)

# items() 获取索引名以及值

for i,v in arr7.items():

print(i,v)

### Series的布尔索引

可以使用布尔索引从Series中筛选满足某些条件的值。

s = pd.Series({"a": -1.2, "b": 3.5, "c": 6.8, "d": 2.9})

bools = s > s.mean() # 将大于平均值的元素标记为 True

print(bools)

# a False

# b True

# c True

# d False

# dtype: bool

print(s[bools])

# b 3.5

# c 6.8

# dtype: float64

### Series的运算

### Series与标量运算

标量会与每个元素进行计算。

s = pd.Series({"a": -1.2, "b": 3.5, "c": 6.8, "d": 2.9})

print(s * 10)

# a -12.0

# b 35.0

# c 68.0

# d 29.0

# dtype: float64

### Series与Series运算

会根据标签索引进行对位计算，索引没有匹配上的会用NaN填充。

s1 = pd.Series([1, 1, 1, 1])

s2 = pd.Series([2, 2, 2, 2], index=[1, 2, 3, 4])

print(s1 + s2)

# 0 NaN

# 1 3.0

# 2 3.0

# 3 3.0

# 4 NaN

# dtype: float64

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
