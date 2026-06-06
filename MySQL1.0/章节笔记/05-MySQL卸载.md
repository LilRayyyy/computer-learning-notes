# MySQL卸载

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 停止MySQL服务

Win + R，输入services.msc打开服务面板。找到MySQL的服务，右键停止。

### 卸载软件

### 方式一：控制面板卸载

### 方式二：MySQL8安装向导卸载

#### 双击安装向导

#### 点击No

选择要卸载的MySQL Server，点击Remove

选择版本，点击Next

选择是否删除数据，之后点击Next

点击Execute，执行删除

删除完成，点击Finish

### 清理残余文件

部分同学需要。如果卸载后还有残余文件，先对残余文件进行清理后再安装。

服务目录：MySQL服务的安装目录

数据目录：默认在C:\ProgramData\MySQL。如果自己单独指定过，就找到自己的数据目录

### 清理服务列表中的服务名

Windows操作系统卸载后MySQL后，如果服务没有卸载干净，可以通过系统管理员在cmd命令行删除服务。

sc delete 服务名

例如：

sc delete MySQL80

### 清理环境变量

删除用户变量和系统变量的Path中关于MySQL的变量。

### 清理注册表

选做，反复安装不成功的，可以尝试。

Win + R，输入regedit打开注册表。

HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Services\Eventlog\Application\MySQL服务 目录删除

HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Services\MySQL服务 目录删除

HKEY_LOCAL_MACHINE\SYSTEM\ControlSet002\Services\Eventlog\Application\MySQL服务 目录删除

HKEY_LOCAL_MACHINE\SYSTEM\ControlSet002\Services\MySQL服务 目录删除

HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Eventlog\Application\MySQL服务 目录删除

HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\MySQL服务 删除

注册表中的ControlSet001、ControlSet002不一定是001和002，可能是ControlSet005、006之类。

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
