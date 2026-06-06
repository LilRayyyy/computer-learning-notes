# Python常见异常

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 异常基类

| 异常 | 说明 |
| --- | --- |
| BaseException | 所有内置异常的基类。它不应该被用户自定义类直接继承（这种情况请使用Exception）。 |
| Exception | 所有内置的非系统退出类异常都派生自此类。所有用户自定义异常也应当派生自此类。 |
| ArithmeticError | 此基类用于派生针对各种算术类错误而引发的内置异常：OverflowError, ZeroDivisionError, FloatingPointError。 |
| BufferError | 当与缓冲区相关的操作无法执行时将被引发。 |
| LookupError | 此基类用于派生当映射或序列所使用的键或索引无效时引发的异常：IndexError, KeyError。这可以通过 codecs.lookup() 来直接引发。 |

### 具体异常

| 异常 | 说明 |
| --- | --- |
| AssertionError | 当 assert 语句失败时将被引发。 |
| AttributeError | 当属性引用或赋值失败时将被引发。 |
| IndexError | 当序列抽取超出范围时将被引发。 |
| KeyError | 当在现有键集合中找不到指定的映射（字典）键时将被引发。 |
| KeyboardInterrupt | 当用户按下中断键 (通常为 Control-C 或 Delete) 时将被引发。 |
| MemoryError | 当一个操作耗尽内存但情况仍可（通过删除一些对象）进行挽救时将被引发。 |
| NameError | 当某个局部或全局名称未找到时将被引发。 |
| OSError | 此异常在一个系统函数返回系统相关的错误时将被引发，此类错误包括 I/O 操作失败例如 文件未找到 或 磁盘已满 等。 |
| SyntaxError | 当解析器遇到语法错误时引发。 |
| TypeError | 当一个操作或函数被应用于类型不适当的对象时将被引发。 |

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
