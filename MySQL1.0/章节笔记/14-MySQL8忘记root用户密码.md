# MySQL8忘记root用户密码

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

忘记root用户密码时，如果此时有其他用户拥有系统库mysql的user表的UPDATE权限，可以由其他用户通过SET语句修改root用户密码。但是如果没有其他用户，或者其他用户没有系统库mysql的user表的UPDATE权限，也没有GRANT（给用户授权）的权限，那么怎么处理呢？操作步骤如下：

#### 先停止MySQL服务

net stop mysql80

新建一个文本文件，文本文件中写一条修改密码的语句

ALTER USER 'root'@'localhost' IDENTIFIED BY '123456';

比如在D盘根目录下新建一个 root_newpasswd.txt 文件。

使用管理员权限运行cmd命令行，运行命令

mysqld --defaults-file="MySQL安装路径的数据目录\my.ini" --init-file="d:\root_newpasswd.txt"

例如：

mysqld --defaults-file="D:\ProgramFiles\MySQL\MySQL80\my.ini" --init-file="d:\root_newpasswd.txt"

命令意思是初始化启动一次数据库，并运行这个修改密码的文件。效果演示如下：

命令执行后，就像卡住了一样。按ctrl + C结束上面的运行命令。

重新启动MySQL服务，用新密码登录即可

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
