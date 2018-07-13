
Trade例子- OKEX
期货名称命名： bch_this_week.OKEX

下单命令说明：

buy - 开多， short - 开空， sell - 平多， cover - 平空， matchPrice - 是否对手价，0为否，1为是， stop - True表示是停止单


self.buy('btc_this_week', price = 7000, volume=1, matchPrice=1, stop=False)
撤单：

每个发出的单都会内部缓存一个orderID，根据这个orderID完成撤单


"""撤限价委托单"""
orderid = self.buy('btc_this_week.OKEX', price = 7000, volume=1, matchPrice=0, stop=False)[0]
self.cancelOrder(orederid)
​
"""撤停止单"""
stoporderid = self.buy('btc_this_week.OKEX', price = 7000, volume=1, matchPrice=0, stop=True)[0]
self.cancelStopOrder(stoporderid)
​
"""撤全部限价单"""
self.cancelAll()
​
"""撤全部停止单"""
self.cancelAllStopOrder()
查询持仓：

查询持仓要如案例先在init中建立posDict，然后在策略里可以直接调用， 注意以下实例策略里这两句是互相关联的


self.posLong = "bch_this_week.OKEX".replace(".","_")+"_LONG"
self.posDict[self.posLong]
查询可平仓:

和查询持仓一样，需要先建立eveningDict


self.posLong = "bch_this_week.OKEX".replace(".","_")+"_LONG"
self.eveningDict[self.posLong]
查询当前tick数据：


def onTick(self,tick):
    '''策略涉及多品种时判断当前tick属于哪一个品种'''
    tick.vtSymbol         
    '''tick信息，其中盘口数据为askPrice1到askPrice10'''
    tick.lastPrice
    tick.lastVolume
    tick.askPrice1
    tick.askVolume1
    tick.bidPrice1
    tick.bidVolume1
查询历史tick信息:

在实盘中需要向示意案例一样自行建立字典用于存储每一个获得的tick，存储后可以直接调用，比如想要调用btc_this_week最近的成交价


self.tickBufferDict['btc_this_week.OKEX'][-1].lastPrice
查询当前bar数据:

首先注意实盘中需要如示意案例一样先在tick中将数据推出到bar才能获得合成的K线数据


def onBar(self,bar):
    """策略涉及多品种时判断当前到达的bar数据属于哪一个品种"""
    bar.vtSymbol
    """bar信息"""
    bar.open
    bar.high
    bar.low
    bar.close
查询历史bar信息：

需要首先向示意案例一样自行建立一个字典用于存贮bar数据后才能调用，比如想要调用最近的收盘价


self.amDict['btc_this_week.OKEX'].close[-1]
self.amDict['btc_this_week.OKEX'].close[-1]