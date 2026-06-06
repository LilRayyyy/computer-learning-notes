# Pandas可视化

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

pandas提供了非常方便的绘图功能，可以直接在DataFrame或Series上调用plot()方法来生成各种类型的图表。底层实现依赖于Matplotlib，pandas的绘图功能集成了许多常见的图形类型，易于使用。

### 单变量可视化

使用sleep（睡眠健康和生活方式）数据集，其中包含13个字段：

person_id：每个人的唯一标识符。

gender：个人的性别（男/女）。

age：个人的年龄（以岁为单位）。

occupation：个人的职业或就业状况（例如办公室职员、体力劳动者、学生）。

sleep_duration：每天的睡眠总小时数。

sleep_quality：睡眠质量的主观评分，范围从 1（差）到 10（极好）。

physical_activity_level：每天花费在体力活动上的时间（以分钟为单位）。

stress_level：压力水平的主观评级，范围从 1（低）到 10（高）。

bmi_category：个人的 BMI 分类（体重过轻、正常、超重、肥胖）。

blood_pressure：血压测量，显示为收缩压与舒张压的数值。

heart_rate：静息心率，以每分钟心跳次数为单位。

daily_steps：个人每天行走的步数。

sleep_disorder：存在睡眠障碍（无、失眠、睡眠呼吸暂停）。

加载数据：

import pandas as pd

df = pd.read_csv("data/sleep.csv")

df.info() # 查看数据集信息

# RangeIndex: 400 entries, 0 to 399

# Data columns (total 13 columns):

# # Column Non-Null Count Dtype

# --- ------ -------------- -----

# 0 person_id 400 non-null int64

# 1 gender 400 non-null object

# 2 age 400 non-null int64

# 3 occupation 400 non-null object

# 4 sleep_duration 400 non-null float64

# 5 sleep_quality 400 non-null float64

# 6 physical_activity_level 400 non-null int64

# 7 stress_level 400 non-null int64

# 8 bmi_category 400 non-null object

# 9 blood_pressure 400 non-null object

# 10 heart_rate 400 non-null int64

# 11 daily_steps 400 non-null int64

# 12 sleep_disorder 110 non-null object

# dtypes: float64(2), int64(6), object(5)

# memory usage: 40.8+ KB

### 柱状图

柱状图用于展示类别数据的分布情况。它通过一系列矩形的高度（或长度）来展示数据值，适合对比不同类别之间的数量或频率。简单直观，容易理解和比较各类别数据。

使用柱状图展示不同睡眠时长的数量。

pd.cut(df["sleep_duration"], [0, 5, 6, 7, 8, 9, 10, 11, 12]).value_counts().plot.bar(

color=["red", "green", "blue", "yellow", "cyan", "magenta", "black", "purple"]

)

### 折线图

折线图通常用于展示连续数据的变化趋势。它通过一系列数据点连接成的线段来表示数据的变化。能够清晰地展示数据的趋势和波动。

使用折线图展示不同睡眠时长的数量。

pd.cut(df["sleep_duration"], [0, 5, 6, 7, 8, 9, 10, 11, 12]).value_counts().sort_index().plot()

### 面积图

面积图是折线图的一种变体，线下的区域被填充颜色，用于强调数据的总量或变化。可以更直观地展示数据量的变化，适合用来展示多个分类的累计趋势。

使用面积图展示不同睡眠时长的数量。

pd.cut(df["sleep_duration"], [0, 5, 6, 7, 8, 9, 10, 11, 12]).value_counts().sort_index().plot.area()

### 直方图

直方图用于展示数据的分布情况。它将数据范围分成多个区间，并通过矩形的高度显示每个区间内数据的频率或数量。可以揭示数据分布的模式，如偏态、峰度等。

使用直方图展示不同睡眠时长的数量。

df["sleep_duration"].value_counts().plot.hist()

### 饼状图

饼状图用于展示一个整体中各个部分所占的比例。它通过一个圆形图形分割成不同的扇形，每个扇形的角度与各部分的比例成正比。能够快速展示各部分之间的比例关系，但不适合用于展示过多的类别或比较数值差异较小的部分。

使用饼状图展示不同睡眠时长的占比。

pd.cut(df["sleep_duration"], [0, 5, 6, 7, 8, 9, 10, 11, 12]).value_counts().sort_index().plot.pie()

### 双变量可视化

### 散点图

散点图通过在二维坐标系中绘制数据点来展示两组数值数据之间的关系。能够揭示两个变量之间的相关性和趋势。

绘制睡眠时间与睡眠质量的散点图。

df.plot.scatter(x="sleep_duration", y="sleep_quality")

### 蜂窝图

蜂窝图是散点图的扩展，通常用于表示大量数据点之间的关系。它通过将数据点分布在一个六边形网格中，每个六边形的颜色代表其中的数据密度。适合展示大量数据点，避免了散点图中的过度重叠问题。

绘制睡眠时间与睡眠质量的蜂窝图。

df.plot.hexbin(x="sleep_duration", y="sleep_quality", gridsize=10)

### 堆叠图

堆叠图用于展示多个数据系列的累积变化。常见的堆叠图包括堆叠柱状图、堆叠面积图等。它通过将每个数据系列堆叠在前一个系列之上，展示数据的累积情况。能够清晰地展示不同部分的相对贡献，适合多个数据系列的比较。

绘制睡眠时间与睡眠质量的堆叠图。

df["sleep_quality_stage"] = pd.cut(df["sleep_quality"], range(11))

df["sleep_duration_stage"] = pd.cut(df["sleep_duration"], [0, 5, 6, 7, 8, 9, 10, 11, 12])

df_pivot_table = df.pivot_table(

values="person_id", index="sleep_quality_stage", columns="sleep_duration_stage", aggfunc="count"

)

df_pivot_table.plot.bar()

设置stacked=True，会将柱体堆叠。

df_pivot_table.plot.bar(stacked=True)

### 折线图

df_pivot_table.plot.line()

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
