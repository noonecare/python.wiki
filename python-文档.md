### self document
> - 软件工程中，提倡把文档和源码写在一起。这样方便同步源码和源码的说明。
> - 为此提倡在源码中写段落文档。python 中段落文档由 """document""" 表示。下面的代码演示了段落代码。
```python
# coding: utf-8
"""
这就是段落注释
"""

def greet():
    print("hello")
```

### 自动生成文档
- 生成 api 文档，执行

```shell
python sphinx-apidoc-script.py . -o build
```
或者
```shell
sphinx-apidoc.exe . -o build
```
给当前目录下所有 modules 生成 modules.rst（根据 module 的 docstring 产生）, <module_name>.rst 文档。

- 生成 index.rst（表示文档的首页）, conf.py 等文档的配置文件

执行
```shell
python sphinx-quickstart.py
```
或者
```shell
sphinx-quickstart.exe
```
回答一系列有关配置的文件，会生成文档的框架，特别的有文档的配置文件 conf.py, 文档的首页 index.rst, 由 rst 转成其他格式（比如 html 格式） 的 Makefile 文件

- 生成 html 文档

执行
```shell
make html
```
生成 html 文档，生成出的 html 文档，格式就像是 python 官档一样。

- Pycharm

Pycharm 提供了可视化的按钮生成文档。我是这样配置的。






python 的官档是用 sphinx 工具生成的。

pycharm 用 sphinx 生成文档非常简单 Tools-> Sphinx QuickStart 就会启动 sphinx 生成文档的 makefile, 然后在命令行执行 make html, 就能生成和 python 官档一样格式的文档, 参见[视频](https://www.youtube.com/watch?v=LQ6pFgQXQ0Q)。参见[sphinx官档](http://www.sphinx-doc.org/en/stable/) 可以了解更多信息，不过我认为，重要的是在源码中把docstring 写好。

python 中 docstring 是会被自动生成到文档。而且 python 中的 docstring 可以自动被 pycharm view->Quick Document 显示出来。

使用 pycharm 时，把鼠标光标放在写文档的位置，Alt+Enter pycharm 会为你自动补上文档的框架，你需要往里面写具体的内容。


### 用 Pycharm 生成文档

- 运行 Tools->Sphinx QuickStart, 会运行 sphinx 需要填一些配置。 这一步运行完后，会产生 source， build 文件夹， Makefile 文件。
- 你可以修改 index.rst 文件， index.rst 是文档的 index 目录。
- 编辑 Run Configuration， 指明 command 为 html, Input 为上一步生成的 source 文件夹， Output 会上一步生成的 build 文件夹。运行这个 task 会在 build 中产生文档。

