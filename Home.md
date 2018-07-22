欢迎来到 vnpy_fxdayu 项目的文档Wiki，请使用右侧的目录来查找内容。

目前vnpy_fxdayu基本实现了数字货币在三大交易所的的交易，包括OKEx的期货和现货交易，火币HUOBI和币安BINANCE的现货交易。

## 项目特色：

1. 基于Python3完成项目优化；
2. 回测效率提高；
3. 策略部分：

    1.持仓信息升级，满足策略中的调用需求；

    2.原版仅支持限价单，fxdayu版本同时支持发限价单和市价单。
4. 交割单的查询
5. 增加HoldingCurrency对象，用于查询账户持有的各数字货币，或者可以虚拟初始头寸。

## 项目安装请参考右侧目录中的[环境安装](https://github.com/xingetouzi/vnpy_fxdayu/wiki/Windows%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85) 条目。

## 项目使用方法：

实盘：

找到实盘交易的启动入口vnpy\trader\run_vnpy.py，打开cmd进入该文件夹路径，输入python run_vnpy.py运行。

回测：

1、在MongoDB存入历史数据；
2、找到策略文件夹vnpy\trader\app\ctaEngine\strategy，直接运行Demo，就可以显示回测数据