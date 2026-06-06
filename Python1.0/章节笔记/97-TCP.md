# TCP

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### 什么是TCP

传输控制协议（TCP：Transmission Control Protocol）是一种面向连接的、可靠的、基于字节流的传输层通信协议。TCP协议的运行可划分为三个阶段：连接建立、数据传送和连接终止。

很多重要的机制保证了TCP的可靠性和强壮性，包括：

使用序号，对收到的TCP报文段进行排序以及检测重复的数据。

使用校验和检测报文段的错误，即无错传输。

使用确认和计时器来检测和纠正丢包或延时。

流控制。

拥塞控制。

丢失包的重传。

### TCP编程

### TCP编程流程

### 案例

TCP服务端：

#### """tcp服务端"""

import socket

# 创建tcp套接字

tcp_socket = socket.socket(family=socket.AF_INET, type=socket.SOCK_STREAM)

# 绑定ip和端口

tcp_socket.bind(("127.0.0.1", 8080))

# 设置监听

tcp_socket.listen(2)

# 等待客户端连接

client_socket, client_addr = tcp_socket.accept()

#### while True:

# 接收数据

recv_data = client_socket.recv(1024)

print(f"{client_addr[0]}:{client_addr[1]}>> {recv_data.decode('utf-8')}")

# 发送数据

client_socket.send("你好".encode("utf-8"))

# 关闭套接字

tcp_socket.close()

TCP客户端：

#### """tcp客户端"""

import socket

# 创建tcp套接字

tcp_socket = socket.socket(family=socket.AF_INET, type=socket.SOCK_STREAM)

# 连接服务器

server_ip = "127.0.0.1"

#### server_port = 8080

tcp_socket.connect((server_ip, server_port))

#### while True:

#### try:

# 发送数据

tcp_socket.send(input(f"{server_ip}:{server_port}<< ").encode("utf-8"))

# 接收数据

recv_data = tcp_socket.recv(1024)

print(f"{server_ip}:{server_port}>> {recv_data.decode("utf-8")}")

#### except KeyboardInterrupt:

#### break

# 关闭套接字

tcp_socket.close()

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
