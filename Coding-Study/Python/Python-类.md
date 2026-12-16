# Python 类

类可以理解为一个模板，实例就是根据这个模板创建出来的、具有差异性的活动类。

-----------------------------------

# 1. 类属性、实例属性

## 1.1 类属性

1. 相当于人类都有“皮肤”这个器官属性。
2. 如果要修改类属性，需要直接通过类本身去修改类属性，不能通过实例去修改类属性。 \
**举个例子**
```python
class Person:

    country = "中国"


person1 = Person()
person2 = Person()

# 通过实例修改类属性（不行）
person1.country = "美国"

print(Person.country)
print(person1.country)
print(person2.country)

# 通过类本身修改类属性
person.country = "日本"

print(Person.country)
print(person1.country)
print(person2.country)
```

运行结果

```python
中国
美国
中国
日本
美国
日本
```
解释： \
（1）person1.country = "美国" 这行代码会为 person1 实例创建一个和类属性同名的实例属性，无法更改类属性本身的数值； \
（2）要想更改类属性，需要通过类本身去修改，所以打印 Person 和 person2 时是和修改后的类属性一致的； \
（3）当实例属性和类属性同名时，如果没指定，就优先打印实例属性，所以第二次的 person1.country 是“美国”，如果要将 person2 里面的类属性打印出来，得 Person.\_\_class\_\_.country 这样写。

3. 需要注意的是，类属性中的列表和字典是全实例共用的，也就是说，如果列表、字典等可变对象需要每个实例独立使用，应该在 \_\_init\_\_() 中创建实例属性，而不是直接定义为类属性。 \
**举个例子**
```python
class Student:

    scores = []  # 类属性


student1 = Student()
student2 = Student()

student1.scores.append(90)

print(student1.scores)
print(student2.scores)
```

运行结果

```python
[90]
[90]
```

解释： \
为什么 student2.scores 也有 90？ \
因为 scores 是类属性，但由于它指向的是一个列表对象，所以两个实例访问的实际上是同一个列表。

## 1.2 实例属性

1. 相当于人类的“肤色”这个外貌属性。
2. 实例不能直接修改类属性，不然代码会自动为当前实例创建一个和类属性同名的实例属性。
**举个例子**
```python
class Person:

    country = "中国"


person1 = Person()
person2 = Person()

person1.country = "美国"

print(Person.country)
print(person1.country)
print(person2.country)
```

运行结果

```python
中国
美国
中国
```

解释： \
当执行 person1.country = "美国" 时，Python 会在 person1 对象上创建一个同名的实例属性，而不会直接修改类属性。 \
Python 访问属性时，通常会先查找实例自身，再查找类及其继承体系。

-----------------------------------

# 2. \_\_init\_\_() 和 \_\_new\_\_() 的区别

-----------------------------------

# 3. 类方法、实例方法、静态方法 

## 3.1 类方法

1. 要加上装饰器 @classmethod 才能将普通函数转化为类方法，另外，cls 代表当前类本身。 类方法主要用于操作类本身属性。 \
2. 类方法有一个很实际的用途——定义不同的对象（也就是实例）创建方式，也叫备用构造方法。 \
**举个例子**
```python
class User:

    def __init__(self, username, age):
        self.username = username
        self.age = age

    @classmethod
    def from_string(cls, user_info):
        username, age = user_info.split("-")
        return cls(username, int(age))


user = User.from_string("admin-25")

print(user.username)
print(user.age)
```

运行结果

```python
admin
25
```

解释： \
通过上面的方法，可以提供不同的对象创建入口。

## 3.2 实例方法

实例方法是定义在类内部，且第一个参数通常为 self 的方法。
它主要用于操作具体对象的数据，也就是实例属性，虽然也可以修改类方法，但通常不会通过其去修改类属性。

## 3.3 静态方法

静态方法是使用 @staticmethod 装饰器定义的方法，不需要 self，也不需要 cls，也就是说静态方法和类及实例没有必然联系，有时候可以将静态方法独立为单独函数。

-----------------------------------

# 4. 继承、方法重写

继续和方法重写可以用生物学上的观念进行一个融会贯通，但不同的是，子类可以继承多个父类的属性和方法。

-----------------------------------

# 5.封装、多态

## 5.1 封装

封装将数据和操作数据的方法组织在一起，并通过一定的方式控制外部对数据的访问，核心思想就是不要让外部随意修改对象内部的数据，而是通过类提供的方法来控制数据的访问和修改。 \
Python 没有像 Java 那样严格的 private、protected、public 访问修饰符，主要通过属性和方法的命名约定实现封装。 \

1. 属性约束

| 写法   | 含义                   | 访问特点                                                     |
|--------|------------------------|--------------------------------------------------------------|
| name   | 公有属性               | 可以直接访问                                                 |
| _name  | 受保护约定（君子协议） | 建议内部使用，但外部依然可以访问                             |
| __name | 私有属性               | 不能直接外部调用（其实还是可以调用的，只是名称被改写了而已） |

2. 访问私有属性的方法 

[1] 普通方法 \
**举个例子**
```python
class Person:

    def __init__(self, name, age):
        self.__name = name
        self.__age = age

    # 获取姓名
    def get_name(self):
        return self.__name

    # 修改姓名
    def set_name(self, name):
        self.__name = name


person = Person("张三", 25)

print(person.get_name())

person.set_name("李四")

print(person.get_name())
```

运行结果

```python
张三
李四
```

解释： \
（1）get_name(self) 负责读取私有属性。 \
（2）set_name(self, name) 负责修改私有属性，在修改属性之前，其实还可以加点验证规则。

[2] 使用 @property 装饰器
**举个例子**
```python
class Person:

    def __init__(self, name):
        self.__name = name

    @property
    def name(self):
        return self.__name


person = Person("张三")

print(person.name)
```

注意：person.name 这里没有括号，但调用的还是 person.name() 这个方法，只是通过 @property 将其包装成了属性访问形式。 \
如果需要修改属性，可以使用 @name.setter：
```python
class Person:

    def __init__(self, name):
        self.__name = name

    @property
    def name(self):
        return self.__name

    @name.setter
    def name(self, value):
        if not value:
            raise ValueError("姓名不能为空")

        self.__name = value


person = Person("张三")

print(person.name)

person.name = "李四"

print(person.name)
```

运行结果：

```python
张三
李四
```

使用 @property 的优势是： \
（1）外部访问方式和普通属性一样。 \
（2）内部仍然可以进行数据验证。 \
（3）不需要暴露实际存储数据的私有属性。

## 5.2 多态

不同的对象可以响应相同的方法调用，但执行各自不同的行为，跟方法重写差不多。 \
Python 多态的一个重要特点：鸭子类型（Duck Typing），Python 是一门动态类型语言，它非常重视对象的行为，而不是对象属于什么类型。 \
经典说法：如果一个东西走起来像鸭子，叫起来也像鸭子，那么我们就可以把它当作鸭子。

**举个例子**
```python
# 定义父类
class DomainProcessor:

    def __init__(self, domains):
        self.__domains = domains

    @property
    def domains(self):
        return self.__domains

    def process(self):
        return self.__domains

# 定义三个子类，继承父类属性的同时，也重写了 process() 方法
class LowerProcessor(DomainProcessor):

    def process(self):
        return [
            domain.lower()
            for domain in self.domains
        ]


class UniqueProcessor(DomainProcessor):

    def process(self):
        return list(set(self.domains))


class OriginalProcessor(DomainProcessor):

    def process(self):
        return self.domains

def execute(processor):
    return processor.process()

domains = [
    "Google.COM",
    "BAIDU.COM",
    "Google.COM",
    "OpenAI.COM"
]

print(OriginalProcessor(domains).process())
print(UniqueProcessor(domains).process())
print(LowerProcessor(domains).process())
```

运行结果

```python
['Google.COM', 'BAIDU.COM', 'Google.COM', 'OpenAI.COM']
['Google.COM', 'OpenAI.COM', 'BAIDU.COM']
['google.com', 'baidu.com', 'google.com', 'openai.com']
```

解释： \
（1）三个子类都重写了父类的 process() 方法； \
（2）同一个方法，却能有不同的效果，也就是多态； \
（3）大写的子类的 process() 方法中，使用 set() 对列表进行了一个去重操作。

-----------------------------------

# 6. 魔术方法

魔术方法的作用就是能让自定义的对象能够像 Python 内置类型（例如 list、str、dict）一样，使用一些内置操作。 \
魔术方法和普通方法有个明显区别，就是魔术方法的命名中左右两边有双下划线，常用的魔术方法如下：

| 魔术方法           | 作用                 | 对应操作             |
|--------------------|----------------------|----------------------|
| \_\_init\_\_()     | 初始化对象           | Student()            |
| \_\_del\_\_()      | 对象销毁时调用       | 对象被回收时         |
| \_\_str\_\_()      | 定义用户友好的字符串 | str(obj)、print(obj) |
| \_\_repr\_\_()     | 定义开发者表示形式   | repr(obj)            |
| \_\_len\_\_()      | 定义对象长度         | len(obj)             |
| \_\_eq\_\_()       | 定义相等比较         | obj1 == obj2         |
| \_\_lt\_\_()       | 定义小于比较         | obj1 < obj2          |
| \_\_add\_\_()      | 定义加法             | obj1 + obj2          |
| \_\_sub\_\_()      | 定义减法             | obj1 - obj2          |
| \_\_mul\_\_()      | 定义乘法             | obj1 * obj2          |
| \_\_getitem\_\_()  | 获取元素             | obj[key]             |
| \_\_setitem\_\_()  | 设置元素             | obj[key] = value     |
| \_\_contains\_\_() | 判断成员             | value in obj         |
| \_\_iter\_\_()     | 定义迭代器           | iter(obj)            |
| \_\_next\_\_()     | 获取下一个元素       | next(obj)            |
| \_\_enter\_\_()    | 进入上下文管理器     | with                 |
| \_\_exit\_\_()     | 退出上下文管理器     | with                 |

**举个例子**
```python
class DomainList:
    def __init__(self, domains):
        self.domains = domains

    def __str__(self):
        return f"当前共有 {len(self.domains)} 个域名"

    def __len__(self):
        return len(self.domains)

    def __getitem__(self, index):
        return self.domains[index]

    def __contains__(self, domain):
        return domain in self.domains


domains = DomainList([
    "google.com",
    "github.com",
    "python.org"
])

print(domains)
print(len(domains))
print(domains[0])
print("github.com" in domains)
```

运行结果：

```python
当前共有 3 个域名
3
google.com
True
```

解释： \
可以看到，使用了魔术方法后，不需要显式调用对象的方法就能使用内置方法，一般要使用内置方法的话，是要 obj.len() 这样的形式调用，但有了魔术方法就能让对象像 python 内置类型一样被使用。