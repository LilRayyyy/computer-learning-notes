# 案例：发送HTTP请求以及获取响应数据

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

import requests

# 一言网的 API 地址

url = 'https://v1.hitokoto.cn/'

# 海外:url = 'https://international.v1.hitokoto.cn'

# 请求参数，指定返回中文内容，这里使用默认的所有类型

params = {

'c': 'a', # 可以根据需要修改类型，a 代表动画，b 代表漫画等

#### 'encode': 'json'

}

#### try:

print(f"正在发送 GET 请求到: {url}，参数: {params}")

response = requests.get(url, params=params)

status_code = response.status_code

#### if status_code == 200:

print(f"请求成功！状态码: {status_code}")

data = response.json()

hitokoto = data['hitokoto']

from_who = data['from_who'] if data['from_who'] else '未知'

print(f"随机名言: {hitokoto} - {from_who}")

#### elif status_code == 404:

print(f"请求的资源未找到！状态码: {status_code}")

#### elif status_code == 500:

print(f"服务器内部错误！状态码: {status_code}")

else:

print(f"发生未知错误，状态码: {status_code}")

except requests.RequestException as e:

print(f"请求过程中出现错误: {e}")

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
