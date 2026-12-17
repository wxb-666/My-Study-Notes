# Python 模块

能降低不同功能代码之间的耦合程度，提升代码复用性和可维护性。一般来说，一个 .py 文件就是一个模块。

--------------------------------

# 1. 模块、函数、类

它们区别是

| 概念             | 主要作用                     | 示例            |
|------------------|------------------------------|-----------------|
| 函数（Function） | 封装一段可重复执行的代码     | `def add():`    |
| 类（Class）      | 封装属性和方法，描述一类对象 | `class Person:` |
| 模块（Module）   | 组织和管理 Python 代码       | `calculate.py`  |

它们之间是相互组合使用的，而不是各自独立。

--------------------------------

# 2. 导入模块

## 2.1 import 模块名/文件名

1. from 模块名/文件名 import 变量名/函数名/类名 
2. 调用模块中的函数/变量/类时，要在前面加上模块名，如 \
模块名.函数名()、模块名.变量名、对象 = 模块名.类名()
3. 第一次导入模块时，Python 会执行模块中的顶层代码，举个例子：
```python
# calculate.py

print("Holle world!")

def add(x1, x2):
    return x1+x2
```
```python
# main.py

import calculate

print(calculate.add(2, 3))
```

执行 main.py，运行结果为

```python
Holle world!
5
```

## 2.2 from 模块名/文件名 import 函数/变量/类

1. 可以从模块中一次性导入多个，用逗号分隔即可。
2. 如果使用 ``` from 模块名 import * ```，要注意一下几点：
> 1. 要是变量/类/函数的名字中以下划线 ``` _ ``` 开头，是无法导入的，只能通过 ``` from 模块名 import _name ``` 这样显示导入才行。
> 2. 要是模块里面使用了 ```__all__ = ["变量", "类", "函数"]``` 指定了默认传入的内容，那直接 ``` from 模块名 import * ``` 时只会导入默认的内容。
3. 不能修改导入模块的变量值：

> 假设 calculate.py 文件定义了一个变量
```python
# calculate.py

number = 100
```

> main.py 里面对 number 变量进行一个修改

```python
# main.py

from calculate import number
import calculate

print(number)

number = 200

print(number)

print(calculate.number)
```

> 运行结果

```python
100
200
100
```

解释： \
可以看到，修改 number 变量里面的数值后，实际上并没有修改掉模块里面的变量值，这其实就是在 main.py 里面重新定义了一个 number 变量，将200赋值给了新变量而已。

4. 模块里面的变量无法修改，但可以修改模块里面的列表和字典：

> 假设 calculate.py 文件定义了一个列表
```python
# calculate.py

numbers = [1, 2, 3]
```

> 在 main.py 里面对这个列表进行一个修改
```python
# main.py

from calculate import numbers
import calculate

numbers.append(4)

print(numbers)
print(calculate.numbers)
```

> 运行结果

```python
[1, 2, 3, 4]
[1, 2, 3, 4]
```

解释： \
这里之所以可以修改成功，因为代码运行时，calculate.py 里面的 numbers 列表和 main.py 里面的 numbers 都指向了同一个内存。

--------------------------------