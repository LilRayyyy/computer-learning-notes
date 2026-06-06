# having

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

having子句后面也写条件。

where是对原表中的记录的筛选。where后面不能出现分组函数。

having是对统计结果（分组函数计算后）的筛选。having后面能出现分组函数。

-- 查询每一个部门的女员工的平均薪资，显示部门编号，部门的名称，该部门的平均薪资

-- 要求，如果没有员工的部门，平均薪资不显示null，显示0

-- 最后只显示平均薪资高于12000的部门

select t_department.did,dname,ifnull(round(avg(salary),2),0)

from t_department left join t_employee

on t_department.did=t_employee.did

where gender='女'

group by t_department.did

having ifnull(round(avg(salary),2),0)>12000;

-- 查询每一个部门薪资超过10000的男女员工的人数，显示部门编号，部门的名称，性别，人数

-- 只显示人数低于3人的

select t_department.did,dname,gender,count(eid)

from t_employee right join t_department

on t_employee.did=t_department.did

where salary>10000

group by t_department.did,gender

having count(eid)<3;

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
