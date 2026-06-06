# 实现并发：Task与asyncio.gather()

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

协程本身只是一个“可暂停的函数”，要实现并发，必须将其包装成任务(Task)并提交给事件循环。

### 任务（Task）的概念

Task是对协程的封装，它自动将协程注册到事件循环中，使其具备被调度和执行的能力。

创建：使用asyncio.create_task(协程对象)。

作用：一旦Task被创建，它就立即开始在后台运行（事件循环会调度它），而主协程无需等待。

### 批量并发执行：asyncio.gather()

asyncio.gather()是用于并发执行多个协程或任务的常用工具。它等待所有传入的任务都完成后，返回它们的结果。

import asyncio

import time

async def my_func(name, delay):

print(f"任务 {name} 开始...")

await asyncio.sleep(delay)

print(f"任务 {name} 完成.")

return f"结果 of {name}"

async def main_concurrent():

print("--- 并发执行（总耗时 max(1s, 2s) = 2s）---")

# 1. 创建 Task：协程被包装成任务，立即启动在后台运行

task1 = asyncio.create_task(my_func("C", 1))

task2 = asyncio.create_task(my_func("D", 2))

# 2. 等待 Task 完成：await asyncio.gather() 等待所有任务结束

# 注意：这里的 await 只是等待结果，任务本身早已开始并发运行。

results = await asyncio.gather(task1, task2)

print(f"所有结果: {results}")

#### if __name__ == "__main__":

start_time = time.time()

asyncio.run(main_concurrent())

print(f"并发总耗时: {time.time() - start_time:.2f}秒")

#### 输出:

--- 并发执行（总耗时 max(1s, 2s) = 2s）---

任务 C 开始...

任务 D 开始...

任务 C 完成.

任务 D 完成.

所有结果: ['结果 of C', '结果 of D']

并发总耗时: 2.01秒

### 并发执行原理

task("C", 1) 打印 "开始..."，遇到 await asyncio.sleep(1)，让出控制权。

事件循环切换到 task("D", 2)，打印 "开始..."，遇到 await asyncio.sleep(2)，让出控制权。

事件循环等待外部 I/O 事件（计时器）。

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
