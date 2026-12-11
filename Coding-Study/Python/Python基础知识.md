# **Python 基础知识**

------------------------------------

# 1. 函数

## 1.1 函数参数

### 1.1.1 可变参数
有时候，我们不知道调用函数时会传入多少个参数。

1. **\*args** \
这里的 **args** 本质上是一个元组（tuple）。

```python
def add(*args):
    print(args)

add(10, 20)
add(10, 20, 30)
add(10, 20, 30, 40)
```

运行结果

```python
(10, 20)
(10, 20, 30)
(10, 20, 30, 40)
```

2. **\*\*kwargs** \
这里的 **kwargs** 本质上是一个字典（dict），勇于接受数量不固定的关键字参数。

```python
def create_user(**kwargs):
    print(kwargs)

create_user(name="张三", age=25, city="北京")
```

运行结果

```python
{'name': '张三', 'age': 25, 'city': '北京'}
```

------------------------------------

## 1.2 嵌套函数

1. 和普通函数一样，也是有输入输出。
2. 只能在父函数内调用其嵌套函数，其他外部函数无法调用别的函数的嵌套函数。
3. 嵌套函数不仅可以读取外部作用域也可以读取全局作用域的变量，由于 Python 遵循 LEGB 变量查找规则，优先读取靠离自己最近的变量。 \
**举个例子**
```python
num = 100

def outer():
    num = 200

    def middle():

        def inner():
            num = 300
            print(num)

        def inner1():
            print(num)

        inner1()

    middle()

outer()
```

运行结果

```python
200
```

解释： \
对于例子中的 inner1() 函数而言，inner() 里面的作用域是局部作用域，函数无法读取局部作用域的变量，而 middle() 和 outer() 属于外部作用域，可以读取到变量，至于最外面的 num ,由于是全局作用域，自然也可以读取到，但由于外部作用域和全局作用域同名，且 outer() 外部作用域的 num 变量离inner1() 更近，所以优先读取到 200。

4. 嵌套函数可以修改外部作用域和全局作用域的变量，但需要加上关键字 nonlocal 和 global。nonlocal 用于修改最近的外部嵌套作用域中的变量，global 用于修改全局作用域中的变量。 \
**举个例子**
```python
num = 100

def outer():
    num = 200

    def middle():
        
        num = 300
        
        def inner():
            nonlocal num
            num = num + 1
            print(num)

        inner()

    middle()

outer()
```

运行结果

```python
301
```

解释： \
对于例子中 inner() ，两个外部作用域都定义了 num，但由于 middle() 作用域里面的 num 最近，所以优先读取300。

------------------------------------

# 2. 数据基本类型

## 2.1 字典

### 2.1.1 字典方法

1. setdefault()：如果字典中不存在指定的 Key，就添加这个 Key，并设置默认值；如果 Key 已经存在，就直接返回该 Key 对应的 Value，不会覆盖原来的值。 
```python
dict.setdefault(key, default)
```

**1. 举个例子：key不存在时**
```python
data = {}

result = data.setdefault("name", "张三")

print(data)
print(result)
```

运行结果

```python
{'name': '张三'}
张三
```

解释： \
因为字典中不存在 "name"，所以： \
（1）自动创建 Key："name"。 \
（2）设置 Value："张三"。 \
（3）返回 Value："张三"。 

**2. 举个例子：key已经存在时**
```python
data = {
    "name": "李四"
}

result = data.setdefault("name", "张三")

print(data)
print(result)
```
运行结果

```python
{'name': '李四'}
李四
```

解释： \
因为 "name" 已经存在，所以： \
（1）不会修改原来的 Value。 \
（2）不会覆盖成 "张三"。 \
（3）直接返回原来的 Value："李四"。

**3. 举个例子：和列表配合，实现一个key对应多个value**
```python
domain_and_slugs = {}

domain = "google.com"

slugs = domain_and_slugs.setdefault(domain, [])

slugs.append("google")
```

执行后，字典变为

```python
{
    "google.com": ["google"]
}
```

继续添加

```python
domain = "google.com"

slugs = domain_and_slugs.setdefault(domain, [])

slugs.append("google-news")
```

执行后，字典变为

```python
{
    "google.com": [
        "google",
        "google-news"
    ]
}
```

解释： \
（1）第一次字典里面没有key，所以创建一个 key，并将这个 key 的 value 设置为空列表。 \
（2）第二次由于字典已经有这个 key 了，所以不会在创建一个 key，会返回这个 key 的 value，value 是一个列表，就可以继续往列表中增加值。