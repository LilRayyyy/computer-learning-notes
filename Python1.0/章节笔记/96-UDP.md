# UDP

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 什么是UDP

用户数据报协议（UDP：User Datagram Protocol）是一个简单的面向数据报的通信协议。UDP只提供数据的不可靠传递，它一旦把应用程序发给网络层的数据发送出去，就不保留数据备份。

UDP避免了协议栈中执行错误检查和纠正处理的开销，适用于对时间有较高要求的应用程序，因为某些场景下丢弃数据包比等待或重传导致延迟更可取。流媒体、在线游戏流量通常使用UDP传输。

### UDP编程

### UDP编程流程

### 案例

UDP服务端：

#### """udp服务端"""

import socket

# 创建udp套接字

udp_socket = socket.socket(family=socket.AF_INET, type=socket.SOCK_DGRAM)

# 绑定ip和端口

udp_socket.bind(("127.0.0.1", 8080))

#### while True:

# 接收数据

recv_data, client_addr = udp_socket.recvfrom(1024)

client_ip = client_addr[0]

client_port = client_addr[1]

print(f"{client_ip}:{client_port}>> {recv_data.decode("utf-8")}")

# 发送数据

udp_socket.sendto("你好".encode("utf-8"), client_addr)

# 关闭套接字

udp_socket.close()

UDP客户端：

#### """udp客户端"""

import socket

# 创建udp套接字

udp_socket = socket.socket(family=socket.AF_INET, type=socket.SOCK_DGRAM)

#### while True:

#### try:

# 发送数据

server_ip = "127.0.0.1"

#### server_port = 8080

udp_socket.sendto(input(f"{server_ip}:{server_port}<< ").encode("utf-8"), (server_ip, server_port))

# 接收数据

recv_data, client_addr = udp_socket.recvfrom(1024)

client_ip = client_addr[0]

client_port = client_addr[1]

print(f"{client_ip}:{client_port}>> {recv_data.decode("utf-8")}")

#### except KeyboardInterrupt:

#### break

# 关闭套接字

udp_socket.close()

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
