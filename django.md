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

