# CSBB Shell
这篇Wiki将会告诉你Shell的运作机制与常用命令
## 运作机制
CSBB Shell依赖于`cmd.exe`进行处理（废话）

首先在`Reload`阶段，Shell将会从`main.bat`继承的属性进行接收，请参阅[`.\Subbatch\shell.bat`](https://github.com/kdXiaoyi/change-sys-by-batch/blob/master/SubBatch/shell.bat)

在之后将会进入一个loop循环。在每个loop中:
- 提示用户输入命令
- 判断命令是否可用
  - 如果不可用则将调用cmd.exe执行
- 进入下一loop

请注意：一些命令将需要管理员权限才可以运行。
## 常用命令
请注意：命令区分大小写
```
语法：
<value> 表示必选值
[value] 表示可选值
```
### `#exit`
返回到CSBB中
### `#reload`
重新载入CSBB Shell环境
### `#wiki`
打开CSBB Shell Wiki
### `#help`
显示帮助信息

