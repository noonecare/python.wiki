django 和 tornado 一样是 python 建立 http server 的  framework。下面就介绍 django 相对于 tornado 优势在哪里，以及 django 为什么这么流行。




### 1. django 的 app, plugin, templates 丰富，可以非常快速的建立功能丰富，格式规范的网站。如果用 tornado 建立同样的功能，你需要写很长很长的代码。用 django-plugin 只需要配置一样即可。

- 有哪些流行的 django-plugin？
> - 注册/登录 [auth]
> - security []
> - anti-spider
> - Home Page
> - 服务器的后台管理， [admin](http://www.runoob.com/django/django-admin-manage-tool.html)
>> - 会有个后台sqlite 数据库，
> - 完善的 test

这些都是 tornado 不具有的，需要花很多代码去实现的。但是在 django 中只要配置一下即可。[相关例子]()

### 2. 对于数据进行了抽象，使得重用代码，只需要在 settings.py 文件中配置文件即可。

- 对于读写记录数据的抽象： Models

- 对于应用的抽象： apps

- 对于处理逻辑的抽象： views




django 沿用 MVC 设计模式，但是和 MVC 略有不同，django 的设计也被称为 [MTV](http://djangobook.com/model-view-controller-design-pattern/)
- M, Model 表示数据
- V, View 处理数据的逻辑
- T， Templates 展现在前端的页面


- 与 tornado 非常不同的就是 Model, Model 通过对数据的抽象，使得程序可以很方便的在多种类型多个不同的数据库上进行切换（只需要改 settings.py 即可）。

- view, viewset。和 MVC 中的 V 表达的含义略有不同。django 的 view 似乎属于 MVC 中的 C（controller）, 连接 数据 和 前端展现。这可能是因为 django 中很多数据连接是在 setting.py 文件中配置出来的有关。

- router

- django 应用是由多个 app 组成的，app 是可复用的 django 应用。正是通过发布 app 使得 django 应用可以复用，进而使得 django 相对于 tornado 提供了大量的现成的引用。要写一个 app 也非常简单，通过执行
```shell
django-admin startapp app_name
```
来新建 app。


- 常用 app
> - django-filter
> - rest_framework
> - session
> - django-compressor
