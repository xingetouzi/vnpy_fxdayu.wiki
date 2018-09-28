欢迎来到 vnpy_fxdayu 项目的文档Wiki，请使用右侧的目录来查找内容。

目前vnpy_fxdayu基本实现了数字货币在三大交易所的的交易，包括OKEx的期货和现货交易，火币HUOBI和币安BINANCE的现货交易，并且保留了CTP期货和外汇OANDA交易所的接口。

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

在下载的文件中，打开example文件夹，按照设置的说明填写配置文件，双击打开 “VNPY - 交易界面.bat” 这个文件，即可进行实盘。同时，我们为数字货币准备了专用的交易界面Crypto_Trader，同样在example文件夹内，双击打开 “VNPY - 数字货币.bat”这个文件，即可进行实盘。

回测：

1、在MongoDB存入历史数据，范例可在下载的文件内找到loadData文件夹，配置好数据库连接，即可导入提供的数据样本，时间跨度2018年1月1日到1月31日；
2、在example文件夹内，有两个和回测有关的配置文件，runBacktesting 是回测，runOptimization 是对回测进行优化。同样的，提供了运行的快捷方式，双击 “VNPY-回测” 可以进行回测，双击 “VNPY-并行优化” 可以得到优化结果

## 属性说明

**onTick(self, tick)**

|属性|描述|
|:--:|:--:| 
|tick.vtSymbol|tick的品种|
|tick.datetime|生成tick的时间|
|tick.lastPrice|最近一个成交事件的成交价|
|tick.lastVolume|最近一个成交事件的成交量|
|tick.askPriceX	|第X挡卖价，X为小于或等于10的整数|
|tick.askVolumeX|第X挡卖量，X为小于或等于10的整数|
|tick.bidPriceX	|第X档买价，X为小于或等于10的整数|
|tick.bidVolumeX|第X档买量，X为小于或等于10的整数|


**onBar(self, bar)**

|属性|描述|
|:--:| :--:|
|bar.datetime|生成bar的时间| 
|bar.vtSymbol|bar的品种|
|bar.open|开盘价|
|bar.high|最高价|
|bar.low|最低价|
|bar.close|收盘价|
|bar.volume|成交量|

**onOrder(self,order)**

|属性|描述|
|:--:|:--:|
|order.status|订单状态，有以下几种|
|STATUS_NOTTRADED|未成交|
|STATUS_CANCELED|已撤销|
|STATUS_PARTTRADED|部分成交|
|STATUS_ALLTRADED|全部成交|
|STATUS_REJECTED|拒单|
|STATUS_UNKNOWN|未知|

调用示例: order.status == STATUS_CANCELLED

|属性|描述|
|:--:|:--:|
|order.rejectedinfo|拒单信息|
|order.direction|订单方向 多：DIRECTION_LONG 空：DIRECTION_SHORT|
|order.offset|订单开平 开：OFFSET_OPEN 平：OFFSET_CLOSE|
|order.vtSymbol|订单品种|
|order.price|委托价格|
|order.totalVolume|委托总量|
|order.tradedVolume|已成交委托量|
|order.thisTradedVolume|本次成交量|

注：拒单返回ErrorCode，请到对应交易所的API文档查询ErrorCode信息

**onTrade(self,order)**

|属性|描述|
|:--:|:--:|
|trade.vtSymbol|本次成交的品种|
|trade.price|本次成交成交均价|
|trade.direction|本次成交方向 DIRECTION_LONG DIRECTION_SHORT|
|trade.offset|开仓还是平仓 OFFSET_OPEN OFFSET_CLOSE|
|trade.volume|本次成交量|

**仓位信息**

|属性|描述|
|:--:|:--:|
|posDict|字典储存的持仓信息|
|vtSymbol+"_LONG"|vtSymbol多仓仓位|
|vtSymbol+"_SHORT"|vtSymbol空仓仓位|

调用示例：self.posDict['BTC18'+'_LONG']

|属性|描述|
|:--:|:--:|
|eveningDict|字典储存的可平仓信息|
|vtSymbol+"_LONG"|vtSymbol多仓可平量|
|vtSymbol+"_SHORT"|vtSymbol空仓可平量|

调用示例：self.eveningDict['BTC18'+'_LONG']
