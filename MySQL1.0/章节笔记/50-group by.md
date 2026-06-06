# group by

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

-- 查询每一个部门的平均薪资

select did,round(avg(salary),2)

from t_employee

#### group by did;

-- 查询每一个部门的平均薪资，显示部门编号，部门的名称，该部门的平均薪资

select t_department.did,dname,round(avg(salary),2)

from t_department left join t_employee

on t_department.did = t_employee.did

group by t_department.did;

-- 查询每一个部门的平均薪资，显示部门编号，部门的名称，该部门的平均薪资

-- 要求，如果没有员工的部门，平均薪资不显示null，显示0

select t_department.did,dname,ifnull(round(avg(salary),2),0)

from t_department left join t_employee

on t_department.did = t_employee.did

group by t_department.did;

with rollup合计

-- 按照部门统计人数

select did,count(*)

from t_employee

#### group by did;

-- 按照部门统计人数，并合计总数

select did,count(*)

from t_employee

#### group by did with rollup;

select

ifnull(did,'合计') as "部门编号",

count(*) as "人数"

from t_employee

#### group by did with rollup;

### 多字段分组

-- 按照不同的部门，不同的职位，分别统计男和女的员工人数

select did,job_id,gender,count(*)

from t_employee

group by did,job_id,gender;

### 分组统计时，select后字段列表的问题

-- 分组统计时，select后面只写和分组统计有关的字段

-- 其他无关字段不要出现，否则会引起歧义

select eid,ename,did,count(*)

from t_employee

#### group by did;

-- eid,ename此时不应该出现在select后面

select did,count(*)

from t_employee

#### group by did;

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
