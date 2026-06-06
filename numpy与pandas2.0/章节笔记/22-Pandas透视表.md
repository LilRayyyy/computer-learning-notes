# Pandas透视表

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 什么是透视表

透视表（pivot table）是各种电子表格程序和其他数据分析软件中一种常见的数据汇总工具。它可以根据多个行分组键和多个列分组键对数据进行聚合，并根据行和列上的分组键将数据分配到各个矩形区域中。

### pivot_table()

pandas中提供了DataFrame.pivot_table()和pandas.pivot_table()方法来生成透视表。两者的区别是pandas.pivot_table()需要额外传入一个data参数指定对哪个DataFrame进行处理。

pivot_table()的参数如下：

| 参数 | 说明 |
| --- | --- |
| values | 待聚合的列，默认聚合所有数值列。 |
| index | 用作透视表行索引的列。即通过哪个（些）行来对数据进行分组，行索引决定了透视表的行维度。 |
| columns | 用作透视表列索引的列。即通过哪个（些）列来对数据进行分组，列索引决定了透视表的列维度。 |
| aggfunc | 聚合函数或函数列表，默认为mean。 |
| fill_value | 用于替换结果表中的缺失值。 |
| margins | 是否在透视表的边缘添加汇总行和列，显示总计。默认值是 False，如果设置为 True，会添加“总计”行和列，方便查看数据的总体汇总。 |
| dropna | 是否排除包含缺失值的行和列。默认为 True，即如果某个组合的行列数据中包含缺失值，则会被排除在外。如果设置为 False，则会保留这些含有缺失值的行和列。 |
| observerd | 是否显示所有组合数据，True:只显示实际存在的组合 |

### 案例：睡眠质量分析透视表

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

### 统计不同睡眠时间，不同压力等级下的睡眠质量

df = pd.read_csv("data/sleep.csv")

sleep_duration_stage = pd.cut(df["sleep_duration"], [0, 5, 6, 7, 8, 9, 10, 11, 12]) # 对睡眠时间进行划分

stress_level_stage = pd.cut(df["stress_level"], 4) # 对压力等级进行划分

print(df.pivot_table(values="sleep_quality", index=[sleep_duration_stage, stress_level_stage], aggfunc="mean"))

# sleep_quality

# sleep_duration stress_level

# (0, 5] (0.991, 3.25] 6.781818

# (3.25, 5.5] 6.161538

# (5.5, 7.75] 5.677778

# (7.75, 10.0] 6.082353

# (5, 6] (0.991, 3.25] 5.876923

# (3.25, 5.5] 6.777778

# (5.5, 7.75] 6.058333

# (7.75, 10.0] 6.438462

### 添加职业作为列维度

print(

df.pivot_table(

values="sleep_quality", index=[sleep_duration_stage, stress_level_stage], columns=["occupation"], aggfunc="mean"

)

)

# occupation Manual Labor Office Worker Retired Student

# sleep_duration stress_level

# (0, 5] (0.991, 3.25] 6.900000 6.350000 6.720000 6.750000

# (3.25, 5.5] 3.300000 7.966667 6.060000 5.650000

# (5.5, 7.75] 4.833333 6.900000 3.200000 6.533333

# (7.75, 10.0] 7.200000 5.977778 5.225000 7.150000

# (5, 6] (0.991, 3.25] 5.220000 6.433333 5.700000 6.533333

# (3.25, 5.5] 5.000000 7.050000 6.900000 9.000000

# (5.5, 7.75] 6.050000 5.300000 5.300000 7.200000

# (7.75, 10.0] 6.475000 4.050000 NaN 7.100000

### 添加性别作为第二个列维度

print(

df.pivot_table(

values="sleep_quality",

index=[sleep_duration_stage, stress_level_stage],

columns=["occupation", "gender"],

aggfunc="mean",

)

)

# occupation Manual Labor Office Worker Retired Student

# gender Female Male Female Male Female Male Female Male

# sleep_duration stress_level

# (0, 5] (0.991, 3.25] 6.75 7.300000 6.700000 6.000 NaN 6.720000 6.100000 7.400000

# (3.25, 5.5] 3.30 NaN 7.100000 9.700 4.850000 6.866667 5.300000 6.700000

# (5.5, 7.75] 4.55 5.400000 5.900000 7.900 NaN 3.200000 6.850000 5.900000

# (7.75, 10.0] 8.40 6.000000 5.180000 6.975 6.600000 4.766667 7.150000 NaN

# (5, 6] (0.991, 3.25] 5.50 4.800000 8.200000 5.550 5.700000 NaN 8.150000 3.300000

# (3.25, 5.5] 5.00 NaN 6.600000 7.500 6.700000 7.100000 9.000000 NaN

# (5.5, 7.75] 6.60 5.500000 4.900000 6.100 4.450000 7.000000 7.066667 7.600000

# (7.75, 10.0] 6.15 6.800000 NaN 4.050 NaN NaN 7.266667 6.975000

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
