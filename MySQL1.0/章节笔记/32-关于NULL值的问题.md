# 关于NULL值的问题

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

| 运算符 | 说明 |
| --- | --- |
| is null或 <=>null | 是NULL |
| is not null | 不是NULL |
| ifnull(x,y) | 当x是NULL时，用y代替 |

示例：

#### use demo;

-- 查询奖金比例为null的员工

select * from t_employee where commission_pct is null;

select * from t_employee where commission_pct <=> null;

-- 查询奖金比例不为null的员工

select * from t_employee where commission_pct is not null;

-- 查询员工的实发工资，实发工资 = 薪资 + 薪资 * 奖金比例

select ename ,salary , commission_pct, salary + salary * ifnull(commission_pct,0) "实发工资" from t_employee;

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
