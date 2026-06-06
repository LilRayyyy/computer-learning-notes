# 系统表全部为InnoDB表

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

从MySQL 8.0开始，mysql系统表和数据字典表使用InnoDB存储引擎，存储在MySQL数据目录下的mysql.ibd表空间文件中。在MySQL 5.7之前，这些系统表使用MyISAM存储引擎，存储在MySQL数据库文件目录下各自的表空间文件中。

查看系统表类型：

SELECT DISTINCT(ENGINE) FROM information_schema.tables;

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
