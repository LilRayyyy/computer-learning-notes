# self

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

### self作为实例传参

self代表类的实例自身。调用实例方法时，实例对象会作为第一个参数被传入。因此，我们调用p.eat()时就相当于调用了Person.eat(p)。

class Person:

#### """人的类"""

#### home = "earth"

def __init__(self, name):

self.name = name

def eat(self):

print("eating...")

def drink(self):

print("drinking...")

p = Person("张三") # 创建一个对象

p.eat() # eating...

Person.eat(p) # eating...

### 通过self在类中调用类的实例属性和实例方法

class Person:

#### """人的类"""

#### home = "earth"

def __init__(self, name):

self.name = name

def eat(self):

print("eating...")

def drink(self):

print("drinking...")

def eat_and_drink(self):

print(self.name) # 在类中调用name

self.eat() # 在类中调用eat()方法

self.drink() # 在类中调用drink()方法

p = Person("张三") # 创建一个对象

p.eat_and_drink()

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
