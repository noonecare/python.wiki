# django Concept

## Overview
django 沿用 MVC 设计模式，但是和 MVC 略有不同，django 的设计也被称为 [MTV](http://djangobook.com/model-view-controller-design-pattern/)
- M, Model 表示数据

> - 与 tornado 非常不同的就是 Model, Model 通过对数据的抽象，使得程序可以很方便的在多种类型多个不同的数据库上进行切换（只需要改 settings.py 即可）。


- V, View 处理数据的逻辑

> - view, viewset。和 MVC 中的 V 表达的含义略有不同。django 的 view 似乎属于 MVC 中的 C（controller）, 连接 数据 和 前端展现。这可能是因为 django 中很多数据连接是在 setting.py 文件中配置出来的有关。

- T， Templates 展现在前端的页面

django 比tornado 方便重用代码
- django 应用是由多个 app 组成的，app 是可复用的 django 应用。正是通过发布 app 使得 django 应用可以复用，进而使得 django 相对于 tornado 提供了大量的现成的引用。要写一个 app 也非常简单，通过执行
```shell
django-admin startapp app_name
```
来新建 app。


- Django 中有功能丰富的 app
> - django-filter
> - rest_framework
> - session
> - django-compressor
> - [admin](http://www.runoob.com/django/django-admin-manage-tool.html)

- Django 自带了 test 工具
