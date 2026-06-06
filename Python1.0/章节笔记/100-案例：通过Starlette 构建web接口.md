# 案例：通过Starlette 构建web接口

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

Starlette 是一个轻量级的 Python 异步 Web 框架，专为构建高性能的异步应用程序而设计，它具有简洁、灵活的特点，并且可以与其他库（如 FastAPI 就是基于 Starlette 构建的）很好地集成。我们可以结合 Starlette 构建一个Web 服务，将上面获取随机名言的功能封装成一个 API 接口，这样可以带来一些优势，例如实现更灵活的交互、支持多用户访问。

Uvicorn：它是一个基于 Python 的 ASGI（Asynchronous Server Gateway Interface）服务器。ASGI 是 Python 中用于异步 Web 应用的标准接口，Uvicorn 能够高效地处理并发请求，基于 uvloop（一个快速的异步事件循环）和 httptools（一个快速的 HTTP 解析器）构建，为 Python 异步 Web 应用提供了高性能的运行环境。

Starlette：是一个轻量级的 Python 异步 Web 框架，它遵循 ASGI 标准，专注于提供简洁、灵活的 API 来构建 Web 应用和服务。Starlette 提供了路由、中间件、请求和响应处理等核心功能，允许开发者快速搭建 Web 应用的逻辑。

协作方式：Uvicorn 为 Starlette 应用提供了运行的基础环境。当你使用 Starlette 编写好一个 Web 应用后，无法直接运行，需要借助像 Uvicorn 这样的 ASGI 服务器来启动和部署

### 安装依赖包

pip install starlette uvicorn requests

### 代码实现

from starlette.applications import Starlette

from starlette.responses import JSONResponse

from starlette.routing import Route

import requests

import uvicorn

# 一言网的 API 地址

HITOKOTO_URL = 'https://v1.hitokoto.cn/'

# 定义异步函数来获取随机名言

async def get_hitokoto():

#### try:

# 请求参数，指定返回中文内容，这里使用默认的所有类型

params = {

'c': 'a', # 可以根据需要修改类型，a 代表动画，b 代表漫画等

#### 'encode': 'json'

}

response = requests.get(HITOKOTO_URL, params=params)

status_code = response.status_code

#### if status_code == 200:

data = response.json()

hitokoto = data['hitokoto']

from_who = data['from_who'] if data['from_who'] else '未知'

return {'hitokoto': hitokoto, 'from_who': from_who}

else:

return {'error': f'请求一言网 API 失败，状态码: {status_code}'}

except requests.RequestException as e:

return {'error': f'请求过程中出现错误: {str(e)}'}

# 定义处理根路径请求的异步函数

async def homepage(request):

result = await get_hitokoto()

return JSONResponse(result)

# 创建 Starlette 应用实例

app = Starlette(debug=True, routes=[

Route('/', homepage),

])

#### if __name__ == "__main__":

# 使用 uvicorn 运行应用

uvicorn.run(app, host='0.0.0.0', port=8000)

### 代码说明

#### get_hitokoto 函数

该函数负责发送 HTTP 请求到一言网的 API，获取随机名言。处理请求过程中可能出现的错误，包括请求失败和网络异常。返回一个包含名言和来源信息的字典，或者包含错误信息的字典。

#### homepage 函数

作为 Web 服务的根路径处理函数。调用 get_hitokoto 函数获取随机名言，并将结果封装成 JSON 响应返回给客户端。

#### Starlette 应用

创建 Starlette 应用实例，并定义路由规则，将根路径 / 映射到 homepage 处理函数。使用 uvicorn 作为ASGI服务器运行应用。

通过 Starlette 构建 Web 服务，将获取随机名言的功能封装成 API 接口，方便其他应用程序调用。虽然 requests 库是同步的，但 Starlette 本身支持异步处理。

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
