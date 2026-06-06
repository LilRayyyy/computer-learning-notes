# SQLAlchemy基本架构

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

SQLAlchemy的架构分层，从下到上可分为DBAPI 层、SQLAlchemy Core（核心层）、SQLAlchemy ORM（对象关系映射层），各组件作用如下：

### DBAPI（数据库通信层）

DBAPI（Database API）是Python数据库接口规范，是SQLAlchemy与底层数据库通信的 “桥梁”。

不同数据库（如 MySQL、PostgreSQL）有各自的 DBAPI 实现（如 pymysql 是 MySQL 的 DBAPI，psycopg2 是 PostgreSQL 的 DBAPI）。SQLAlchemy 通过适配这些 DBAPI，实现对多种数据库的兼容。

### SQLAlchemy Core（核心层）

Core是SQLAlchemy的 “基础工具集”，提供了SQL表达式语言、数据库连接管理等核心能力，即使不使用 ORM，也能通过 Core 操作数据库。

### Schema / Types

定义数据库的模式（Schema）和数据类型（Types）。

Schema对应数据库的表、列、约束等结构（比如定义一张表有哪些字段、字段类型是什么）。Types封装了数据库支持的数据类型（如 Integer、String、DateTime 等），并提供 Python 类型与数据库类型的映射。

### SQL Expression Language

用Python代码生成SQL语句的 “表达式语言”。

它允许你用面向对象的方式编写 SQL（比如用 table.c.column == value 表示 WHERE column = value），既保留了 SQL 的灵活性，又能避免手写 SQL 带来的语法错误和安全问题（如 SQL 注入）。

### Engine

管理数据库连接的 “引擎”，是与数据库交互的 “入口”。

Engine 负责创建和维护数据库连接，还会集成连接池（Connection Pooling）和方言（Dialect）。

### Connection Pooling

管理数据库连接池，提升数据库操作性能。

连接池会预先创建一批数据库连接并复用，避免频繁创建 / 销毁连接的开销，尤其在高并发场景下能显著提高效率。

### Dialect

处理 “方言” 差异，适配不同数据库的 SQL 语法和特性。

不同数据库（如 MySQL 和 PostgreSQL）的 SQL 语法、函数可能有差异（比如 MySQL 的 LIMIT 和 PostgreSQL 的 LIMIT/OFFSET 用法不同）。Dialect 会对这些差异做 “翻译”，让上层代码能以统一的方式操作不同数据库。

### SQLAlchemy ORM（对象关系映射层）

在Core的基础上，提供象关系映射（ORM）能力，让开发者可以用 “类和对象” 的方式操作数据库（比如用 User 类对应 users 表，用 user = User(name="Alice") 表示新增一条用户记录）。

ORM本质是对Core的 “封装”—— 它会把面向对象的操作（如创建对象、查询对象）自动转换为Core能理解的 SQL 表达式通过，最终 Engine 执行。这样开发者可以更聚焦于业务逻辑，而无需关注底层SQL实现。

### 核心组件

引擎（Engine）

Engine 是与数据库的连接入口，负责管理连接池和执行 SQL 语句。

基类（Base）

所有 ORM 模型的父类，用于统一管理数据库表结构。

会话（Session）

用于执行数据库操作的会话对象，负责暂存、提交、回滚数据操作。

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
