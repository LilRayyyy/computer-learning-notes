# Padas的数据聚合、转换、过滤函数

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### DataFrameGroupBy对象

对DataFrame对象调用groupby()方法后，会返回DataFrameGroupBy对象。

df = pd.read_csv("data/employees.csv") # 读取员工数据

print(df.groupby("department_id")) # 按department_id分组，返回DataFrameGroupBy对象

# <pandas.core.groupby.generic.DataFrameGroupBy object at 0x0000024FCBAFD700>

这个对象可以看成是一种特殊形式的 DataFrame，里面隐藏着若干组数据，但是在没有应用累计函数之前不会计算。GroupBy对象是一种非常灵活的抽象类型。在大多数场景中，可以将它看成是DataFrame的集合。

### 查看分组

通过groups属性查看分组结果，返回一个字典，字典的键是分组的标签，值是属于该组的所有索引的列表。

print(df.groupby("department_id").groups) # 查看分组结果

# {10.0: [100], 20.0: [101, 102], 30.0: [14, 15, 16, 17, 18, 19]...

通过get_group()方法获取分组。

print(df.groupby("department_id").get_group(50)) # 获取分组为50的数据

# employee_id first_name last_name email...

# 20 120 Matthew Weiss MWEISS...

# 21 121 Adam Fripp AFRIPP...

# 22 122 Payam Kaufling PKAUFLIN...

### 按列取值

print(df.groupby("department_id")["salary"]) # 按department_id分组，取salary列

# <pandas.core.groupby.generic.SeriesGroupBy object at 0x0000022456D6F2F0>

这里从原来的DataFrame中取某个列名作为一个Series组。与GroupBy对象一样，直到我们运行累计函数，才会开始计算。

print(df.groupby("department_id")["salary"].mean()) # 计算每个部门平均薪资

# department_id

# 10.0 4400.000000

# 20.0 9500.000000

# 30.0 4150.000000

### 按组迭代

GroupBy对象支持直接按组进行迭代，返回的每一组都是Series或DataFrame。

for dept_id,group in df.groupby("department_id"):

print(f"当前组为{dept_id}，组里的数据情况{group.shape}:")

print(group.iloc[:,0:3])

print("-------------------")

# 当前组为10.0，组里的数据情况(1, 10):

# employee_id first_name last_name

# 100 200 Jennifer Whalen

# -------------------

# 当前组为20.0，组里的数据情况(2, 10):

# employee_id first_name last_name

# 101 201 Michael Hartstein

# 102 202 Pat Fay

...

### 按多字段分组

salary_mean = df.groupby(["department_id", "job_id"])[

["salary", "commission_pct"]

].mean() # 按department_id和job_id分组

print(salary_mean.index) # 查看分组后的索引

# MultiIndex([( 10.0, 'AD_ASST'),

# ( 20.0, 'MK_MAN'),

# ( 20.0, 'MK_REP'),

# ( 30.0, 'PU_CLERK'),

# ( 30.0, 'PU_MAN'),

# ...

print(salary_mean.columns) # 查看分组后的列

# Index(['salary', 'commission_pct'], dtype='object')

按多个字段分组后得到的索引为复合索引。

可通过reset_index()方法重置索引。

print(salary_mean.reset_index())

# department_id job_id salary commission_pct

# 0 10.0 AD_ASST 4400.000000 NaN

# 1 20.0 MK_MAN 13000.000000 NaN

# 2 20.0 MK_REP 6000.000000 NaN

# 3 30.0 PU_CLERK 2780.000000 NaN

# 4 30.0 PU_MAN 11000.000000 NaN

也可以在分组的时候通过as_index = False参数（默认是True）重置索引。

salary_mean = df.groupby(["department_id", "job_id"], as_index=False)[

["salary", "commission_pct"]

].mean() # 按department_id和job_id分组

print(salary_mean)

# department_id job_id salary commission_pct

# 0 10.0 AD_ASST 4400.000000 NaN

# 1 20.0 MK_MAN 13000.000000 NaN

# 2 20.0 MK_REP 6000.000000 NaN

# 3 30.0 PU_CLERK 2780.000000 NaN

# 4 30.0 PU_MAN 11000.000000 NaN

### cut()

pandas.cut()用于将连续数据（如数值型数据）分割成离散的区间。可以使用cut()来将数据划分为不同的类别或范围，通常用于数据的分箱处理。

cut()部分参数说明：

| 参数 | 说明 |
| --- | --- |
| x | 要分箱的数组或Series，通常是数值型数据。 |
| bins | 切分区间的数值列表或者整数。如果是整数，则表示将数据均匀地分成多少个区间。如果是列表，则需要指定每个区间的边界。 |
| right | 默认True，表示每个区间的右端点是闭区间，即包含右端点。如果设置为False，则左端点为闭区间。 |
| labels | 传入一个列表指定每个区间的标签。 |

df = pd.read_csv("data/employees.csv") # 加载员工数据

salary = pd.cut(df.iloc[9:16]["salary"], 3)

print(salary)

# 9 (8366.667, 11000.0]

# 10 (5733.333, 8366.667]

# 11 (5733.333, 8366.667]

# 12 (5733.333, 8366.667]

# 13 (5733.333, 8366.667]

# 14 (8366.667, 11000.0]

# 15 (3092.1, 5733.333]

# Name: salary, dtype: category

# Categories (3, interval[float64, right]): [(3092.1, 5733.333] < (5733.333, 8366.667] <

# (8366.667, 11000.0]]

salary = pd.cut(df.iloc[9:16]["salary"], [0, 10000, 20000])

print(salary)

# 9 (0, 10000]

# 10 (0, 10000]

# 11 (0, 10000]

# 12 (0, 10000]

# 13 (0, 10000]

# 14 (10000, 20000]

# 15 (0, 10000]

# Name: salary, dtype: category

# Categories (2, interval[int64, right]): [(0, 10000] < (10000, 20000]]

salary = pd.cut(df.iloc[9:16]["salary"], 3, labels=["low", "medium", "high"])

print(salary)

# 9 high

# 10 medium

# 11 medium

# 12 medium

# 13 medium

# 14 high

# 15 low

# Name: salary, dtype: category

# Categories (3, object): ['low' < 'medium' < 'high']

### 分组聚合

df.groupby("分组字段")["要聚合的字段"].聚合函数()

df.groupby(["分组字段", "分组字段2", ...])[["要聚合的字段", "要聚合的字段2", ...]].聚合函数()

### 常用聚合函数

| 方法 | 说明 |
| --- | --- |
| sum() | 求和 |
| mean() | 平均值 |
| min() | 最小值 |
| max() | 最大值 |
| var() | 方差 |
| std() | 标准差 |
| median() | 中位数 |
| quantile() | 指定位置的分位数，如quantile(0.5) |
| describe() | 常见统计信息 |
| size() | 所有元素的个数 |
| count() | 非空元素的个数 |
| first | 第一行 |
| last | 最后一行 |
| nth | 第n行 |

### 一次计算多个统计值

可以通过agg()或aggregate()进行更复杂的操作，如一次计算多个统计值。

df = pd.read_csv("data/employees.csv") # 读取员工数据

# 按department_id分组，计算salary的最小值，中位数，最大值

print(df.groupby("department_id")["salary"].agg(["min", "median", "max"]))

# min median max

# department_id

# 10.0 4400.0 4400.0 4400.0

# 20.0 6000.0 9500.0 13000.0

# 30.0 2500.0 2850.0 11000.0

# 40.0 6500.0 6500.0 6500.0

# 50.0 2100.0 3100.0 8200.0

### 多个列计算不同的统计值

也可以在agg()中传入字典，对多个列计算不同的统计值。

df = pd.read_csv("data/employees.csv") # 读取员工数据

# 按department_id分组，统计job_id的种类数，commission_pct的平均值

print(df.groupby("department_id").agg({"job_id": "nunique", "commission_pct": "mean"}))

# job_id commission_pct

# department_id

# 10.0 1 NaN

# 20.0 2 NaN

# 30.0 2 NaN

# 40.0 1 NaN

# 50.0 3 NaN

### 重命名统计值

可以在agg()后通过rename()对统计后的列重命名。

df = pd.read_csv("data/employees.csv") # 读取员工数据

# 按department_id分组，统计job_id的种类数，commission_pct的平均值

print(

df.groupby("department_id")

.agg(

{"job_id": "nunique", "commission_pct": "mean"},

)

.rename(

columns={"job_id": "工种数", "commission_pct": "佣金比例平均值"},

)

)

# 工种数 佣金比例平均值

# department_id

# 10.0 1 NaN

# 20.0 2 NaN

# 30.0 2 NaN

# 40.0 1 NaN

# 50.0 3 NaN

### 自定义函数

可以向agg()中传入自定义函数进行计算。

df = pd.read_csv("data/employees.csv") # 读取员工数据

def f(x):

#### """统计每个部门员工last_name的首字母"""

result = set()

#### for i in x:

result.add(i[0])

#### return result

print(df.groupby("department_id")["last_name"].agg(f))

# department_id

# 10.0 {W}

# 20.0 {F, H}

# 30.0 {B, T, R, C, K, H}

# 40.0 {M}

# 50.0 {O, E, K, S, W, L, P, D, C, V, B, T, M, J, F, ...

注意：函数中的df.groupby("department_id")返回的DataFrameGroupBy可以理解为多个组对应的DataFrame的集合。df.groupby("department_id")["last_name"]返回的SeriesGroupBy可以理解为多个组对应的series集合。所以在使用agg或者后面的transform、filter对数据进行处理的时候，传递给自定义函数的参数是一个Series

### 分组转换

聚合操作返回的是对组内全量数据缩减过的结果，而转换操作会返回一个新的全量数据。数据经过转换之后，其形状与原来的输入数据是一样的。

### 通过transform()将每一组的样本数据减去各组的均值，实现数据标准化

df = pd.read_csv("data/employees.csv") # 读取员工数据

print(df.groupby("department_id")["salary"].transform(lambda x: x - x.mean()))

# 0 4666.666667

# 1 -2333.333333

# 2 -2333.333333

# 3 3240.000000

# 4 240.000000

### 通过transform()按分组使用平均值填充缺失值

df = pd.read_csv("data/employees.csv") # 读取员工数据

na_index = pd.Series(df.index.tolist()).sample(30) # 随机挑选30条数据

df.loc[na_index, "salary"] = pd.NA # 将这30条数据的salary设置为缺失值

print(df.groupby("department_id")["salary"].agg(["size", "count"])) # 查看每组数据总数与非空数据数

def fill_missing(x):

# 使用平均值填充，如果平均值也为NaN，用0填充

if np.isnan(x.mean()):

#### return 0

return x.fillna(x.mean())

df["salary"] = df.groupby("department_id")["salary"].transform(fill_missing)

print(df.groupby("department_id")["salary"].agg(["size", "count"])) # 查看每组数据总数与非空数据数

### 分组过滤

过滤操作可以让我们按照分组的属性丢弃若干数据。

例如，我们可能只需要保留commission_pct不包含空值的分组的数据。

commission_pct_filter = df.groupby("department_id").filter(

lambda x: x["commission_pct"].notnull().all()

) # 按department_id分组，过滤掉commission_pct包含空值的分组

print(commission_pct_filter)

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
