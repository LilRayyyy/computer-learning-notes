# MySQL实例初始化失败问题

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 初始化系统库失败之中文乱码问题

例如：mysqld: File '.\绐︽枃褰?bin.index' not found (OS errno 2 - No such file or directory)

解决方案：设置→系统→系统信息→重命名这台电脑→重命名为非中文

### MySQL服务启动失败

MySQL error 1042: Unable to connect to any of the specified MySQL hosts

解决方案：

专业版操作系统：电脑→管理→本地用户和组→组→双击Administrators→添加→高级→把NETWORK SERVICE添加到Administrators组

家庭版操作系统：Win + R，输入services.msc→找到MySQL80（点击鼠标右键）→属性→登录选项卡下将选择的此账户改为选择本地系统账户→之后重新执行excute

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
