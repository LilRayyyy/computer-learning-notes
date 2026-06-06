# 2 秒后，计时器事件完成，事件循环恢复 task("D", 2)，它打印 "完成"。

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

await asyncio.gather() 收到所有结果并返回。

### 顶级Task退出，事件循环终止

import asyncio

import time

async def my_func(name, delay):

print(f"任务 {name} 开始...")

await asyncio.sleep(delay)

print(f"任务 {name} 完成.")

return f"结果 of {name}"

async def main_concurrent():

print("--- 并发执行（总耗时 max(1s, 2s) = 2s）---")

asyncio.create_task(my_func("C", 1))

asyncio.create_task(my_func("D", 2))

#### if __name__ == "__main__":

start_time = time.time()

asyncio.run(main_concurrent())

print(f"并发总耗时: {time.time() - start_time:.2f}秒")

#### 输出:

--- 并发执行（总耗时 max(1s, 2s) = 2s）---

任务 C 开始...

任务 D 开始...

并发总耗时: 0.00秒

### 高级控制与协程的限制

### 协程的限制：阻塞 I/O

协程在单线程中运行。如果协程代码中包含阻塞 I/O（如 time.sleep()、requests.get() 等同步库调用），整个事件循环和所有其他协程都会被卡住，并发能力将失效。

解决方案：隔离阻塞操作

使用 asyncio.to_thread()（Python 3.9+）或 loop.run_in_executor() 将阻塞代码交给线程池或进程池去执行，从而隔离阻塞，避免卡住主事件循环。

import requests

async def fetch_blocking_url(url):

# 将同步的 requests.get() 扔到另一个线程中执行

response = await asyncio.to_thread(requests.get, url)

return response.status_code

### 超时处理：asyncio.wait_for()

用于为单个可等待对象设置明确的超时时间。

async def slow_task():

await asyncio.sleep(5)

async def main_timeout():

#### try:

# 任务必须在 2 秒内完成

await asyncio.wait_for(slow_task(), timeout=2.0)

except asyncio.TimeoutError:

print("任务超时！")

### 任务取消：Task.cancel()

用于请求取消一个正在运行的Task。被取消的Task会抛出asyncio.CancelledError异常，协程应捕获此异常进行资源清理。

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
