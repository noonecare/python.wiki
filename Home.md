

介绍 python 中重要的概念。 主要包括：
## 1. 开发中好的实践
### 1.1 [测试](https://github.com/noonecare/python/wiki/%E5%8D%95%E5%85%83%E6%B5%8B%E8%AF%95)
### 1.2 [IDE](https://github.com/noonecare/python/wiki/Pycharm-%E5%AE%9E%E8%B7%B5%E6%93%8D%E4%BD%9C)
### 1.3 [文档](https://github.com/noonecare/python/wiki/python-%E6%96%87%E6%A1%A3)


## 2. 容易误解的语法，比较有特点的语法
### 2.1 [装饰器/decorator](https://github.com/noonecare/python/wiki/%E8%A3%85%E9%A5%B0%E5%99%A8-decorator)
### 2.2 名称空间
 - python 有四种方式可以引入 namespace
     - import
     - def
     - class
     - 声明变量, 比如 a = 3, 会引入 a 变量。 global a ，会引入全局变量 a。
     - \_\_init\_\_.py 能把目录变成 package 也可以认为是引入了 namespace。常常会在 __init__.py 文件中写 import XXX as YY 语句。
 - 引用包的路径
    - .pth 文件
    - 解释器的 site-packages 目录
    - PYTHONPATH 环境变量
 - 包内引用
    - 包内引用 module，使用 from . import 的形式， from . 会从当前路径中找 module 引入。

### 2.3 reflect
 - \_\_dict\_\_
 - dir()

### 2.3 [Descriptor(Key Word: Access Interception)](https://github.com/noonecare/python/tree/develop/grammar/descriptor-demo)
 - 新式类，旧式类
     - 继承之 object 的类称为新式类，python3 中所有类都是新式类（说明 python3 是纯粹的面向对象语言），Python2 中有旧式类（不是新式类的类），说明 python2 不是纯粹的面向对象语言。
 - Attribute Access
     - 存在 object a, 执行 a.foo 时，实际是上执行 a.\_\_getattribute\_\_("foo"), 如果\_\_getattribute\_\_ 找不到 "foo", 就会调用 a.\_\_getattr\_\_("foo") ，如果 \_\_getattr\_\_ 找不到 "foo", \_\_getattr\_\_ 会报异常。
     - \_\_getattr\_\_ method 可以被重写，改变默认行为。\_\_getattribute\_\_ 也可以被重写，不过\_\_getattribute\_\_ 几乎没有人去重写它， 因为 \_\_getattribute\_\_ 就是 python access attribute 的机制。
     - \_\_getattribute\_\_ 的详细机制如下：
         - 如果 a 属于 type 类型
             - 查找 a 中是否有名为 "foo" 的 data descriptor, 如果有返回这个 data descriptor 的值，如果没有继续搜索。
             - 查看 a \_\_dict\_\_ 中是否有 "foo" 属性，如果有返回这个属性的值；如果没有继续搜索。
             - 查看 a 中是否有名为 "foo" 的 non data descriptor, 如果有返回这个 non data descriptor 的值，如果没有继续搜索。
             - 沿着 a 的 mrb 属性解析路径，找 a 的 parent class, 对于 parent class 采用和查找 a 的属性一致的方式，查找 a 的 parent class 的属性。
             - 如果找遍 mrb 还找不到属性，就 raise AttributeError。
         - 如果 a 不属于 type 类型。
             - 查找 a 的 \_\_dict\_\_ 中是否有名为 “foo” 的属性，如果有，返回这个属性的值，如果没有，继续搜索。
             - 查找 type(a) 的 foo 属性， type(a) 属于 type 类型，按照刚才提到的搜索 type 的属性值的方式搜索 type(a) 的属性值。

### 2.4 Descriptor
     - [descriptor 只能作为 class attribute 的值，不能作为 instance attribute 的值](http://stackoverflow.com/questions/12599972/descriptors-as-instance-attributes-in-python)。
     - object a 中有 \_\_get\_\_, \_\_set\_\_ method, a 就是 data descriptor。
     - object a 中有 \_\_get\_\_ method, 没有 \_\_set\_\_ method， a 就是 non-data descriptor。
     - descriptor(比如称为 d) 经常作为另一个 object(比如记为 o) 的 attribute 的 value(这就是常常说的 d descriptor attached to object o)。 调用 descriptor 时， 比如 o.d 时，实际执行的是 d.\_\_get\_\_(o)。
     - @property, @staticmethod, @classmethod 这三种 decorator 都是用 descriptor 和 decorator 的技术实现的。descriptor 也常常被称为 custom property。


### 2.5 GIL(Global Interpreter Lock)
    - python 中的线程必须和 python 解释器运行在同一个 CPU core 上（这就是 GIL），因此 GIL python 线程没法利用多核。
    - python 中进程不受 GIL 影响，可以利用多核。（在java 中线程就是进程。在python 以及操作系统中线程和进程不同，一个进程可以有多个线程， 线程没有独立的地址空间，进程有独立的地址空间。一个进程的变量，对于另外的进程不一定可见，这一点在多进程编程时要小心）
    - C Extension 也不受 GIL 影响，可以使用多核。

### 2.6 Managed Context（with 语句）
    - [进入 managed context 自动会执行 \_\_enter\_\_ 方法，从 managed context 中出来自动会执行 \_\_exit\_\_ 方法](https://github.com/noonecare/python/blob/develop/grammar/managed_context_demo.py)。
    - 对于读写文件特别方法。 文件类的 \_\_exit\_\_ 方法一般会负责关闭文件描述符。

### 2.7 异常处理: finally 后面的语句，无论放生什么情况都一定会执行。
### 2.8 协程(coroutine)
     - coroutine 指的是不同的 subprogram 之间相互交叉的执行，subprogram 有多个 entry point。
     - python 中经常用 yield 来写 coroutine。 比如简单的写一个[程序](https://github.com/noonecare/python/blob/develop/grammar/coroutine_demo.py)，这个程序，有三个 coroutine（A, B, C）, A 随机给出石头剪刀布， B 也随机给出石头剪刀布， C 比较 A 和 B 谁赢了，并且记录 A 一共赢了几局。（模拟几个人打牌是最常举的 coroutine 的例子）。
     - yield 除了表示 coroutine ， 在事件驱动模型中也常常用来写并发，比如在 Tornado 写并发操作时就用到了 yield。 twisted 中也会用到。

### 2.9 函数语言特性（使得一些运算变得简洁）
 - 列表表达式
     - a = range(100); b = [a ** a for i in a]
 - lambda 表达式
    - lambda x: x + 1
 - map, reduce, filter 等函数
    - a = range(100); b = filter(lambda x: x > 50, a)

### 2.10 小技巧
 - [字符串前的 r, b, u 前缀](https://github.com/noonecare/python/blob/develop/grammar/string_prefix_demo.py)：
 - 每种语言都有元字符， / 就是常用的元字符。r 前缀，表示之后的字符串都是字面量，不是元字符的含义。（晚出现的语言一般都有这样的前缀，比如 C# 中是 @）
 - u 表示是 unicode （非常明显的特点是 / 是跳脱符）。
 - b 前缀，表示是字符串的 bytes, 而不是字符串。

### 2.11 \_\_file\_\_ 变量
 - 表示当前文件的完整路径， 如果需要以当前源码所在的路径为基准，写相对路径，就会用到这个变量。
 - 比如写测试用例，测试数据和测试代码的相对路径是不变的，这时候，用 __file__ 来加载测试数据就非常方便。

>> - slice list
>>> - a[-1] 表示 a list 的最后一个元素
>>> - a[m:n] 表示 a 中 m 到 n 个元素组成的 list
>>> - a[1] 表示 a 中第 2 个元素
>>> - zip(a, b),  a list 和 b list 配对组成的 list

>> - dict
>>> - update
>>> - 有 2-tuple 组成的 list 可以直接生成 dict, dict(zip(a, b)) 如果 a, b 是 list 的话。
>>> - del

>> - enumerate 函数
>>> - for 循环，要索引，可以使用 enumerate 函数。

>> - tuple 赋值
a, b = 1, 2

>> - [args, kwargs](https://github.com/noonecare/python/blob/develop/grammar/args-kwargs-demo.py)

>> - 访问权限
>>> - \_ 开头的变量以及方法，不应当直接访问。
>>> - \_\_ 开头的变量以及方法（ private ）， 从外部访问时，比较麻烦，不要访问这样的变量。

>> - \_\_slot\_\_  [减小内存占用](https://github.com/noonecare/python/blob/develop/grammar/solt_save_mem_demo.py)



> - Cython: C Extension for Python


###  常用的一些包

python 简单，很大部分原因，就在于有现成的包可用(而且 python 的文档比 java/scala 要规范)。良好的编程规范，以及熟悉常用的包 比熟悉 python 中不常用的语法要重要。学习这些包时，重在理解概念。

 - webserver
     - [tornado](https://github.com/noonecare/python/blob/feature/webserver/webserver/tornado.md)
     - django

 - 文件系统/目录

 - 数据分析： [pandas](https://github.com/noonecare/python/tree/develop/pandas-demo)
     - 数据的写入写出
         - read_csv, read_json, read_excel, read_sql 使得 pandas 读入带 schema 的数据非常方便。
         - to_csv, to_json, to_excel, to_sql 使得 pandas 把 DataFrame 写出非常方便。
         - DataFrame
             - Series
             - 单机版的 sql
             - map, apply method


 - 科学计算: numpy
 - 事件驱动： [twisted](https://github.com/noonecare/python/wiki/twisted-programming)
 - 读取配置文件： configparser
 - 读取命令行： [argparser](https://docs.python.org/3/library/argparse.html)， 重要的概念有： 位置参数，可选参数，参数类型。
 - 记日志: logging
 - 爬虫：
     - urllib
     - requests
     - scrapy
 - 打包： setuptools
 - 调用外部程序： subprocess
 - 数据库
     - sqlite
     - mysql
     - hive/impala
 - 文本
     - [正则表达式](https://github.com/noonecare/python/wiki/%E6%AD%A3%E5%88%99%E8%A1%A8%E8%BE%BE%E5%BC%8F)
     - nltk
 - 时间
 - [测试](https://github.com/noonecare/python/wiki/%E5%8D%95%E5%85%83%E6%B5%8B%E8%AF%95)
 - Garbage Collection
