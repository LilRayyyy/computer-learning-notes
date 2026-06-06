# 第一个FastAPI程序

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 创建新的项目

### 安装依赖

pip install fastapi

pip install uvicorn

### 创建一个 main.py 文件并写入以下内容:

from fastapi import FastAPI

app = FastAPI()

@app.get("/")

def read_root():

return {"Hello": "World"}

@app.get("/items/{item_id}")

def read_item(item_id: int, q: str | None = None):

return {"item_id": item_id, "q": q}

函数前没有加async（同步函数）：

本质：定义一个普通的同步函数，不能在内部使用 await，所有操作都会阻塞当前线程直到完成。

适用场景：函数内部是纯计算逻辑（无 I/O 操作），或使用的库只有同步实现（如某些旧的数据库驱动）。

执行机制：FastAPI 会将同步函数自动放入线程池执行（默认线程池大小为 os.cpu_count() * 5），因此多个同步请求会被分配到不同线程并行处理，不会完全阻塞所有请求，也就是说，可以同时处理多个请求并发，但是在单个线程上，还是会阻塞的。另外当同步操作耗时过长（如秒级）时，还会因线程池耗尽导致后续请求排队。

### 在pycharm终端中通过以下命令运行服务器

uvicorn main:app --reload

uvicorn main:app 命令含义如下:

main：main.py 文件（一个 Python "模块"）。

app：在 main.py 文件中通过 app = FastAPI() 创建的对象。

--reload：让服务器在更新代码后重新启动。仅在开发时使用该选项

### 浏览器查看效果

使用浏览器访问 http://127.0.0.1:8000/items/5?q=iphone17 。

你将会看到如下 JSON 响应：

你已经创建了一个具有以下功能的 API：

通过 路径 / 和 /items/{item_id} 接受 HTTP 请求。

以上 路径 都接受 GET 操作（也被称为 HTTP 方法）。

/items/{item_id} 路径 有一个 路径参数 item_id 并且应该为 int 类型。

/items/{item_id} 路径 有一个可选的 str 类型的 查询参数 q

### 交互式API文档

现在访问 http://127.0.0.1:8000/docs，你会看到自动生成的交互式 API 文档（由 Swagger UI生成）：

### 直接通过程序启动uvicorn服务

from fastapi import FastAPI

import uvicorn

app = FastAPI()

@app.get("/")

async def read_root():

return {"Hello": "World"}

@app.get("/items/{item_id}")

async def read_item(item_id: int, q: str | None = None):

return {"item_id": item_id, "q": q}

#### if __name__ == "__main__":

# 直接在代码中启动uvicorn服务器

uvicorn.run(

app="main:app", # 指定要运行的FastAPI应用实例

host="0.0.0.0", # 允许外部访问（本地可通过127.0.0.1或localhost访问）

port=8000, # 端口号

reload=True # 开发模式：代码修改后自动重启（生产环境需去掉）

)

函数前加async def（异步函数）

本质：定义一个异步协程（coroutine），支持在函数内部使用 await 调用其他异步操作（如异步数据库查询、异步 HTTP 请求等）。

适用场景：函数内部包含I/O 密集型操作（如网络请求、文件读写、数据库操作等），且这些操作有对应的异步实现（如 asyncpg 异步数据库、aiohttp 异步 HTTP 库）。

执行机制：FastAPI 会通过 Python 的 asyncio 库处理这些异步请求，这种情况下，请求的处理是“真正的异步”。当遇到 await 时，会暂时让出 CPU 控制权，控制权会被交还给事件循环，允许 FastAPI 在当前请求的 I/O 操作（例如，异步数据库查询或 HTTP 请求）等待期间，继续处理其他请求，从而提高并发效率。

#### 异步和同步函数的选择

异步函数（async def）：FastAPI 会直接在事件循环中运行，遇到 await 时自动切换任务，充分利用异步性能。

同步函数（def）：FastAPI 会自动将其放入一个线程池中执行，避免阻塞事件循环（但本质仍是同步执行，无法并行处理）。

总结：

只要涉及 I/O 操作（如数据库、网络请求），优先用 async def 并配合异步库，发挥 FastAPI的异步优势。

纯计算逻辑或无异步库可用时，用 def 即可（FastAPI 会自动处理线程池，无需手动管理）。

### 也可以直接在pycharm中创建fastapi工程

### 程序说明

### 导入依赖

from fastapi import FastAPI

import uvicorn

### 创建FastAPI实例

app = FastAPI()

这里的变量 app 会是 FastAPI 类的一个「实例」。

这个实例将是创建你所有 API 的主要交互对象。

### 创建一个路径操作

.get("/")以及.get("/items/{item_id}")

### 路径

这里的「路径」指的是 URL 中从第一个 / 起的后半部分。

所以，在一个这样的 URL 中：https://example.com/items/foo，路径是：/items/foo

「路径」也通常被称为「端点」或「路由」。

开发 API 时，「路径」是用来分离「关注点」和「资源」的主要手段。

### 操作

这里的「操作」指的是一种 HTTP「方法」。

下列之一：

#### POST

#### GET

#### PUT

DELETE

以及更少见的几种：

#### OPTIONS

#### HEAD

#### PATCH

#### TRACE

在 HTTP 协议中，你可以使用以上的其中一种（或多种）「方法」与每个路径进行通信。在开发 API 时，你通常使用特定的 HTTP 方法去执行特定的行为。

通常使用：

POST：创建数据。

GET：读取数据。

PUT：更新数据。

DELETE：删除数据。

因此，在 OpenAPI 中，每一个 HTTP 方法都被称为「操作」。

### 定义一个路径操作装饰器

@app.get("/")以及@app.get("/items/{item_id}")

告诉 FastAPI 在它下方的函数负责处理如下访问请求：

请求路径为/items/{item_id},使用 get 操作

你也可以使用其他的操作：

@app.post()

@app.put()

@app.delete()

以及更少见的：

@app.options()

@app.head()

@app.patch()

@app.trace()

### 定义路径操作函数

#### 以这个函数为例

@app.get("/items/{item_id}")

async def read_item(item_id: int, q: str| None = None):

路径："/items/{item_id}"

操作： get。

函数：是位于装饰器下方的函数（位于 @app.get("/") 下方）。

每当 FastAPI接收一个使用GET方法访问/items/{item_id}的请求时这个函数会被调用。

在这个例子中，它是一个 async 函数。你也可以将其定义为常规函数而不使用 async def

### 返回内容

return {"item_id": item_id, "q": q}

你可以返回一个 dict、list，像 str、int 一样的单个值，等等。会自动转换为 JSON

### 启动uvicorn服务器

#### if __name__ == "__main__":

# 直接在代码中启动uvicorn服务器

uvicorn.run(

app="main:app", # 指定要运行的FastAPI应用实例

host="0.0.0.0", # 允许外部访问（本地可通过127.0.0.1或localhost访问）

port=8000, # 端口号

reload=True # 开发模式：代码修改后自动重启（生产环境需去掉）

)

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
