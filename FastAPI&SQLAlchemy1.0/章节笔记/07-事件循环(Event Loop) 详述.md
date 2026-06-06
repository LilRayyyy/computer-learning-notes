# 事件循环(Event Loop) 详述

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

事件循环是协程并发模型的核心，它是负责调度、管理和执行所有协程的“心脏”。其工作流程如下：

### 注册任务

注册后，协程就被注册到事件循环中等待执行，如下3种情况都会实现注册。

asyncio.run(main_coro)(顶级注册，启动程序)

目的：启动整个异步程序。

机制：asyncio.run()负责创建EventLoop，并将传入的顶级协程main_coro隐式地包装成一个Task并运行。这个Task成为整个EventLoop的主要任务。

用途：作为程序的入口点。

asyncio.create_task(coro)(最常用，实现并发)

目的：实现并发执行。

机制：将协程对象（coroutine object）立即包装成一个Task，并将其添加到EventLoop的队列中，使其可以立即开始在后台运行，而调用者无需等待。

用途：启动多个任务，然后通过asyncio.gather()等待它们的结果。

await coro(隐式注册，实现串行)

目的：实现串行等待。

机制：当EventLoop正在运行一个协程A，协程A遇到await coro_B时，EventLoop内部会隐式地将coro_B注册为一个任务，并开始执行它。但此时EventLoop必须等待coro_B完成，才能让A协程恢复执行。

用途：确保代码按顺序执行。

### 启动协程

事件循环开始运行，选择一个就绪的协程开始执行。

一般是在程序的同步部分（通常是if__name__=="__main__":）调用asyncio.run(main_coroutine)，并传入您的顶级协程对象。asyncio.run()负责实例化一个EventLoop对象，并将传入的main_coroutine包装成一个Task，并将其添加到EventLoop中。调用EventLoop对象的run_until_complete()方法。此时，EventLoop进入一个永不停止的whileTrue循环，选择第一批就绪任务（即main_coroutineTask）开始执行。

### 遇到 await

协程执行到 await 关键字，表示它即将开始一个耗时的 I/O 等待。让出控制权： 协程主动暂停（挂起），将 I/O 操作注册到事件循环的监控中，然后将控制权交还给事件循环。

### 切换任务

事件循环发现当前协程暂停了，它会立即选择下一个处于“就绪”状态的协程继续执行。

### I/O完成通知

当 I/O 操作（例如 3 秒的网络等待）完成后，操作系统会通知事件循环：“这个 I/O 已经准备好了！”

### 恢复协程

事件循环将先前挂起的协程重新标记为“就绪”，并在合适的时机让它从上次 await 的地方恢复执行。

### 终止与清理(TheEnd)

EventLoop持续运行上述1-6步。

如果EventLoop发现它的顶级Task(main)已经完成，它立即触发退出机制。

此时EventLoop强制取消所有仍在运行的子Task，然后关闭EventLoop，程序退出。

### 事件循环伪代码模型

任务列表 = [Task1, Task2, ...]

#### while True:

# 1. 检查 I/O 事件，更新任务状态

# (例如：Task2 等待的网络响应已到达，将 Task2 标记为 '就绪')

已完成的I O = monitor_io_events()

# 2. 选取就绪任务执行

#### for task in 就绪任务队列:

task.run_until_await() # 运行直到遇到下一个 await

# 3. 检查是否所有任务都已完成

#### if not 任务列表 and not 正在等待I O:

#### break

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
