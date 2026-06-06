# order by

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

asc代表升序，desc代表降序，默认升序。

-- 查询员工信息，按照薪资从高到低

select * from t_employee

#### order by salary desc;

-- 查询每一个部门薪资超过10000的男女员工的人数，显示部门编号，部门的名称，性别，人数

-- 只显示人数低于3人的，按照人数升序排列

select t_department.did,dname,gender,count(eid)

from t_employee

#### right join t_department

on t_employee.did=t_department.did

where salary>10000

group by t_department.did,gender

having count(eid)<3

order by count(eid);

-- 查询员工的薪资，按照薪资从低到高，薪资相同按照员工编号从高到低

select *

from t_employee

order by salary asc,eid desc;

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
