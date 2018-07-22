**目录**

- [安装Anaconda](#安装Anaconda)
- [安装MongoDB](#安装MongoDB)
- [安装vnpy_fxdayu](#安装vnpy_fxdayu)

## 安装Anaconda

本项目针对Python3 完成适配，项目的运行环境必须为Python 3.6 64位版本，推荐的Anaconda版本为5.2.0，下载地址：[Anaconda3-5.2.0-Windows-x86_64](https://repo.anaconda.com/archive/Anaconda3-5.2.0-Windows-x86_64.exe)。

安装Anaconda时，除了选择自定义安装目录外，选项 Add Anaconda to my PATH environment variable 需要打钩，如果跳过此步骤，之后需要手动在系统环境变量里添加项目变量。

## 安装MongoDB

MongoDB是一套基于分布式文件储存的NoSQL数据库系统，在Python中使用十分方便，也是 vnpy_fxdayu 项目所使用的主要数据库，下载的地址：[MongoDB](https://www.mongodb.com/download-center#community)。

安装时同样除了选择自定义安装目录外，建议不要修改任何其他的配置。MongoDB默认安装路径为C:\Program Files\MongoDB\Server\3.6\，以下操作基于该默认路径。

创建保存数据用的数据库目录：

1. 在C:\创建data目录
2. 在C:\data\目录下创建db和log目录

然后在C:\Program Files\MongoDB\Server\4.0\目录下创建数据库配置文件mongod.cfg，并输入以下内容后保存：

    systemLog:
        destination: file
        path: c:\data\log\mongod.log
    storage:
        dbPath: c:\data\db

最后我们需要将MongoDB启动注册为Windows服务。打开cmd（命令提示符），请在cmd图标上点击鼠标右键，选择以管理员身份运行（尤其是Windows 10！）。

在cmd中运行以下内容，安装Windows服务：

    "C:\Program Files\MongoDB\Server\3.6\bin\mongod.exe" --config "C:\Program Files\MongoDB\Server\3.6\mongod.cfg" --install

然后启动服务：

    net start MongoDB

如果看到“MongoDB服务已经启动成功”，则说明已经成功安装。

## 安装vnpy_fxdayu

从[Github上的代码页面](https://github.com/xingetouzi/vnpy_fxdayu)，点击页面右上角的绿色按钮[Clone or download]， 选择[Download ZIP]，将文件下载到本地，并解压。

1. 安装插件
打开解压后的文件夹，按住键盘Shift点击鼠标右键，如果是Win7系统点击“在此处打开命令窗口”运行cmd，如果是Win10系统则点击“在此处打开PowerShell窗口”。输入命令：pip install TA_Lib-0.4.10-cp36-cp36m-win_amd64.whl ，回车并等待安装结束。然后输入：pip install msgpack-0.5.6-cp36-cp36m-win_amd64.whl ，回车结束安装。

2. 安装 vnpy_fxdayu 主程序

双击install.bat自动执行安装。安装过程中若出现http访问失败等报错，可能是因为网络访问的原因，建议重试。

安装好后，进入之前解压文件夹，双击Run.bat，即可启动VnTrader交易系统。安装完成
   

