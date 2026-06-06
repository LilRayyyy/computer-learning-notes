# DataFrame数据分析入门

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 加载数据集

使用weather（天气）数据集。其中包含6个字段：

date：日期，年-月-日格式。

precipitation：降水量。

temp_max：最高温度。

temp_min：最低温度。

wind：风力。

weather：天气状况。

import pandas as pd

df = pd.read_csv("data/weather.csv")

print(type(df)) # 查看df类型

print(df.shape) # 查看df形状

print(df.columns) # 查看df的列名

print(df.dtypes) # 查看df各列数据类型

df.info() # 查看df基本信息

pandas与Python常用数据类型对照：

| pandas类型 | Python类型 | 说明 |
| --- | --- | --- |
| object | string | 字符串类型 |
| int64 | int | 整型 |
| float64 | float | 浮点型 |
| datetime64 | datetime | 日期时间类型 |

### 查看部分数据

### 通过head()、tail()获取前n行或后n行

print(df.head())

print(df.tail(10))

### 获取一列或多列数据

#### 加载一列数据

df_date_series = df["date"] # 返回的是Series

df_date_dataframe = df[["date"]] # 返回的是DataFrame

#### 加载多列数据

df[["date", "temp_max", "temp_min"]] # 获取多列数据

### 按行获取数据

loc：通过行标签获取数据

df.loc[1] # 获取行标签为1的数据

df.loc[[1, 10, 100]] # 获取行标签分别为1、10、100的数据

iloc：通过行位置获取数据

df.iloc[0] # 获取行位置为0的数据

df.iloc[-1] # 获取行位置为最后一位的数据

### 获取指定行与列的数据

df.loc[1, "precipitation"] # 获取行标签为1，列标签为precipitation的数据

df.loc[:, "precipitation"] # 获取所有行，列标签为precipitation的数据

df.iloc[:, [3, 5, -1]] # 获取所有行，列位置为3，5，最后一位的数据

df.iloc[:10, 2:6] # 获取前10行，列位置为2、3、4、5的数据

df.loc[:10, ["date", "precipitation", "temp_max", "temp_min"]] # 通过行列标签获取数据

### 分组聚合计算

df.groupby("分组字段")["要聚合的字段"].聚合函数()

df.groupby(["分组字段", "分组字段2", ...])[["要聚合的字段", "要聚合的字段2", ...]].聚合函数()

将数据按月分组，并统计最大温度和最小温度的平均值

df["month"] = pd.to_datetime(df["date"]).dt.to_period("M").astype(str) # 将date转换为 年-月 的格式

df_groupby_date = df.groupby("month") # 按month分组，返回一个分组对象(DataFrameGroupBy)

month_temp = df_groupby_date[["temp_max", "temp_min"]] # 从分组对象中选择特定的列

month_temp_mean = month_temp.mean() # 对每个列求平均值

# 以上代码可以写在一起

month_temp_mean = df.groupby("month")[["temp_max", "temp_min"]].mean()

# temp_max temp_min

# month

# 2012-01 7.054839 1.541935

# 2012-02 9.275862 3.203448

# 2012-03 9.554839 2.838710

# 2012-04 14.873333 5.993333

# 2012-05 17.661290 8.190323

分组后默认会将分组字段作为行索引。如果分组字段有多个，得到的是复合索引。

#### 分组频数计算

统计每个月不同天气状况的数量。

df.groupby("month")["weather"].nunique()

# date

# 2012-01 4

# 2012-02 4

# 2012-03 4

# 2012-04 4

# 2012-05 3

### 基本绘图

plot()：pandas 提供的绘图方法，它基于 matplotlib 库。将前面计算得到的均值结果绘制成图表，默认情况下会绘制折线图，其中 "month" 作为 x 轴，"temp_max" 和 "temp_min" 的均值作为 y 轴。

df.groupby("month")[["temp_max", "temp_min"]].mean().plot() # 使用plot绘制折线图

### 常用统计值

可通过describe()查看常用统计信息。

df.describe() # 查看常用统计信息

df.describe().T # 行列转置

可通过include参数指定要统计哪些数据类型的列。

df.describe(include="all") # 统计所有列

df.describe(include=["float64"]) # 只统计数据类型为float64的列

### 常用排序方法

nlargest(n, [列名1, 列名2, …])：按列排序的最大n个

nsmallest(n, [列名1, 列名2, …])：按列排序的最小n个

sort_values([列名1, 列名2, …], asceding=[True, False, …])：按列升序或降序排序

drop_duplicates(subset=[列名1, 列名2])：按列去重

#### 找到最高温度最大的30天

通过nlargest()找出temp_max最大的30条数据。

df = pd.read_csv("data/weather.csv")

df.nlargest(30, "temp_max")

#### 从最高温度最大的30天中找出最低温度最小的5天

通过nlargest()找出temp_min最小的5条数据。

df.nlargest(30, "temp_max").nsmallest(5, "temp_min")

#### 找出每年的最高温度

df["year"] = pd.to_datetime(df["date"]).dt.to_period("Y").astype(str) # 将date转换为 年 格式

df_sort = df.sort_values(["year", "temp_max"], ascending=[True, False]) # 按year升序，temp_max降序排序

df_sort.drop_duplicates(subset="year") # 按year去重

# date precipitation temp_max temp_min wind weather year

# 228 2012-08-16 0.0 34.4 18.3 2.8 sun 2012

# 546 2013-06-30 0.0 33.9 17.2 2.5 sun 2013

# 953 2014-08-11 0.5 35.6 17.8 2.6 rain 2014

# 1295 2015-07-19 0.0 35.0 17.2 3.3 sun 2015

### 案例：简单数据分析练习

使用employees（员工）数据集，其中包含10个字段：

employee_id：员工id。

first_name：员工名称。

last_name：员工姓氏。

email：员工邮箱。

phone_number：员工电话号码。

job_id：员工工种。

salary：员工薪资。

commission_pct：员工佣金比例。

manager_id：员工领导的id。

department_id：员工的部门id。

### 加载数据

import pandas as pd

df = pd.read_csv("data/employees.csv") # 加载员工数据

### 查看数据

print(df.head()) # 查看前5行

df.info() # 查看数据信息

print(df.describe()) # 查看统计信息

print(df.shape) # 查看数据形状

### 找出薪资最低、最高的员工

print(df[df["salary"] == df["salary"].min()]) # 找出最低薪资的员工

print(df.loc[df["salary"] == df["salary"].min()]) # 找出最低薪资的员工

print(df.loc[df["salary"] == df["salary"].max()]) # 找出最高薪资的员工

print(df.sort_values("salary").head(1)) # 使用排序的方法找出最低薪资的员工

print(df.sort_values("salary", ascending=False).head(1)) # 使用排序的方法找出最高薪资的员工

### 找出薪资最高的10名员工

print(df.nlargest(10, "salary")) # 薪资最高的10名员工

### 查看所有部门id

print(df["department_id"].unique()) # 所有部门id

### 查看每个部门的员工数

print(df.groupby("department_id")["employee_id"].count().rename("employee_count")) # 查看每个部门的员工数

### 绘图

df.groupby("department_id")["employee_id"].count().rename("employee_count").plot(kind="bar")

### 薪资的分布

print(df["salary"].mean()) # 平均值

print(df["salary"].std()) # 标准差

print(df["salary"].median()) # 中位数

### 找出平均薪资最高的部门id

print(df.groupby("department_id")["salary"].mean().nlargest(1)) # 平均薪资最高的部门

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
