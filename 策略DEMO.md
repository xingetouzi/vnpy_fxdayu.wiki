from vnpy.trader.vtConstant import *

from vnpy.trader.app.ctaStrategy.ctaTemplate import (CtaTemplate,HistoryData,BarGenerator,ArrayManager)

from collections import defaultdict

import numpy as np

import talib as ta

########################################################################

class exampleStrategy(CtaTemplate):
    
    """配对交易策略"""

    className = 'exampleStrategy'

    author = 'vnpy_fxdayu'

    # 策略交易标的
    symbolList = []                  # 初始化为空
    posDict = {}                     # 仓位数据缓存
    eveningDict = {}                 # 可平仓量数据缓存
    bondDict = {}                    # 保证金数据缓存
    
    
    ##### Start your code here ############
    # 参数列表，保存了参数的名称
    paramList = []

    # 变量列表，保存了变量的名称
    varList = []

    # 同步列表，保存了需要保存到数据库的变量名称
    syncList = ['posDict',
                'eveningDict',
                'bondDict']
    ########### End your code here ###########

    # ----------------------------------------------------------------------
    def __init__(self, ctaEngine, setting):
        """Constructor"""
        super(exampleStrategy, self).__init__(ctaEngine, setting)   
    # ----------------------------------------------------------------------
    def onInit(self):
        """初始化策略（必须由用户继承实现）"""
        
        """默认合成1分钟bar，vnpy同时支持合成更长时间的bar，详见vnpy-BarGenerator"""
        # 创建K线合成器对象
        self.bgDict = {
            sym: BarGenerator(self.onBar)
            for sym in self.symbolList
        }
        
        # 创建数组容器
        self.amDict = {
            sym: ArrayManager()
            for sym in self.symbolList
        }

        # 创建tick数据缓存容器
        self.tickBufferDict = {
            sym: []
            for sym in self.symbolList
        }
        
        #### Start your code here #########
        # 在这里初始化策略的参数和变量
        
        ### End your code here #########
        self.putEvent()

    # ----------------------------------------------------------------------
    def onStart(self):
        """启动策略（必须由用户继承实现）"""
        self.putEvent()

    # ----------------------------------------------------------------------
    def onStop(self):
        """停止策略（必须由用户继承实现）"""
        self.putEvent()

    # ----------------------------------------------------------------------
    def onTick(self, tick):
        """收到行情TICK推送"""
   
        self.bgDict[tick.vtSymbol].updateTick(tick)
        self.tickBufferDict[tick.vtSymbol].append(tick)        
      
        ##### Start your code here #######
        
        
        ######## End your code here ######
        # 同步数据到数据库, 可自行选择是否同步
        self.saveSyncData()
        # 发出状态更新事件
        self.putEvent()

    # ----------------------------------------------------------------------
    def onBar(self, bar):
        """收到Bar推送（必须由用户继承实现）"""
        self.amDict[bar.vtSymbol].updateBar(bar)

        ##### Start your code here #######
        
        
        ######## End your code here ######

        self.putEvent()


    # ----------------------------------------------------------------------
    def onOrder(self, order):
        """收到委托变化推送（必须由用户继承实现）"""
        ##### Start your code here #######
        
        
        ######## End your code here ######
        pass

    # ----------------------------------------------------------------------
    def onTrade(self, trade):
        """收到成交信息推送（必须由用户继承实现）"""
        ##### Start your code here #######
        
        
        ######## End your code here ######        
        self.putEvent()

    # ----------------------------------------------------------------------
    def onStopOrder(self, so):
        """停止单推送"""
        pass