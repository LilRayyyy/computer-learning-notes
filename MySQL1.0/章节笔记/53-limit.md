# limit

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

limit子句是用于分页显示结果。

limit m,n：

n：表示最多该页显示几行

m：表示从第几行开始取记录，第一个行的索引是0

m = (page-1)*n，page表示第几页

如每页最多显示5条，n=5：

第1页，page=1，m = (1-1)*5 = 0; limit 0,5

第2页，page=2，m = (2-1)*5 = 5; limit 5,5

第3页，page=3，m = (3-1)*5 = 10; limit 10,5

-- 查询员工表的数据，分页显示，每页显示5条记录

-- 第1页

select * from t_employee limit 0,5;

-- 第2页

select * from t_employee limit 5,5;

-- 第3页

select * from t_employee limit 10,5;

-- 查询所有的男员工信息，分页显示，每页显示3条，第2页

select *

from t_employee

where gender='男'

limit 3,3;

-- 查询每一个编号为偶数的部门，显示部门编号，名称，员工数量

-- 只显示员工数量>=2的结果，按照员工数量升序排列

-- 每页显示2条，显示第1页

select t_department.did,dname,count(eid)

from t_employee

#### right join t_department

on t_employee.did=t_department.did

where t_department.did%2=0

group by t_department.did

having count(eid)>=2

order by count(eid)

limit 0,2;

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
