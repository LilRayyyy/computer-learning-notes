# async和await

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

在Python 3.5+中，协程通过async和await关键字实现。

### 定义协程函数：async def

使用async def关键字定义的函数就是协程函数，它返回一个协程对象。

import asyncio

# 这是一个协程函数

async def hello():

print("Hello")

# await 关键字只能在协程函数内部使用

await asyncio.sleep(1) # 模拟I/O操作

print("World")

# 调用 hello() 不会立即执行，只会返回一个协程对象

coro_obj = hello()

print(type(coro_obj)) # 输出: <class 'coroutine'>

### 挂起与恢复：await关键字

await是协程的灵魂，它用于暂停当前协程的执行，并等待一个可等待对象（Awaitable，通常是另一个协程或I/O操作）完成。

遇到await时：当前协程让出CPU控制权，进入“挂起”状态。

事件循环（EventLoop）接管：它会去调度执行其他处于“就绪”状态的协程。

等待对象完成后：事件循环会把控制权交还给被挂起的协程，使其从await之后继续执行。

### 运行协程：事件循环

事件循环是管理和调度所有协程的核心机制。在Python3.7+中，我们使用asyncio.run()启动事件循环。

import asyncio

import time

async def my_func(name, delay):

print(f"任务 {name} 开始")

# 遇到 await，协程让出控制权

await asyncio.sleep(delay)

print(f"任务 {name} 完成")

return f"任务 {name} 结果"

async def main_sync():

print("--- 串行执行（总耗时 1s + 2s = 3s）---")

# await 串行执行：必须等待前一个 task 完成，才会开始下一个

await my_func("A", 1)

await my_func("B", 2)

#### if __name__ == "__main__":

start_time = time.time()

asyncio.run(main_sync())

print(f"串行耗时: {time.time() - start_time:.2f}秒")

#### 输出:

--- 串行执行（总耗时 1s + 2s = 3s）---

#### 任务 A 开始

#### 任务 A 完成

#### 任务 B 开始

#### 任务 B 完成

串行耗时: 3.02秒

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
