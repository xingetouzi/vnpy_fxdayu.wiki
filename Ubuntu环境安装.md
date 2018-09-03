下载Linux版本的Anaconda3，地址：https://www.anaconda.com/download/#linux

后面根据提示按回车或者输入yes即可，要注意一下在提示是否要在.bashrc文件中更新PATH变量时，一定要输入Yes：

安装完毕之后执行如下命令让bash的配置文件即时生效

source ~/.bashrc

由于vnpy最近对python3的兼容，需要安装future模块，ImportError: No module named 'Queue'

pip install future

安装依赖项
执行如下两行命令分别安装应用软件和pip的库

sudo apt-get install mongodb
sudo apt-get install libboost-all-dev
sudo apt-get install cmake
sudo apt-get install git 
sudo apt-get install libsnappy-dev
sudo apt-get install python-snappy

准备编译工具
apt-get install build-essential
apt-get install python-dev

安装vn.py
下载vn.py的最新版：https://github.com/xingetouzi/vnpy_fxdayu

解压zip后，打开terminal，运行install.sh脚本来安装vn.py：

bash install.sh
该脚本会自动安装vn.py的相关依赖库。